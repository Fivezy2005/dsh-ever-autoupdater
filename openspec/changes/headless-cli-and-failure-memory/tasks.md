# Tasks

## 1. 无头通道择路

- [x] 1.1 `plugin/dsh-ever-autoupdater/lib/index.js` 新增 `headlessCli(execPath, exists)`：官方布局优先、社区版 NEXT 回落、都没有返回 `null`。验证：单测 `headlessCli: the official dsh CLI wins, the older plugin-cli.js is the fallback`——两种布局各自命中、同时存在时官方优先、全无返回 `null`。
- [x] 1.2 `headlessApply()` 改用该候选的命令文件与前缀；找不到时报告"这台安装里没有无头通道"，且不写失败记忆。验证：单测覆盖 `null` 分支的返回文本；`node --test test/` 通过。
- [x] 1.3 新增 `installedVersion(profileDir, name)`，无头通道成功后再核对磁盘版本，不符按失败处理。验证：单测 `installedVersion` 读普通包、作用域包、坏 JSON、缺包四种情况。

## 2. 错误文本可读

- [x] 2.1 `describeProcessFailure()` 丢纯符号行、优先 `ERR_*`/`Error:`/`installation rejected`/`Cannot find module`、避开 `dsh: warning:`、保留尾部三行、截断 600 字符。验证：单测三种输出——只有符号行与 `Node.js v24.21.0`（还原本次故障）→ 返回 `Error: Cannot find module …`；带 `dsh: warning:` 噪声 → 仍取 `ERR_PNPM_FETCH_404`；空输出 → `exit code N`。

## 3. 失败记忆

- [x] 3.1 无头通道的"安装失败"与"磁盘版本不符"返回带 `blameTarget: true`；环境类失败不带。验证：单测断言两种失败的返回值含 `blameTarget`，`null` 分支不含。
- [x] 3.2 `failed-versions.json` 每项记录 `host`（失败时宿主版本）。验证：单测跑一轮失败后读文件，断言 `target` 与 `host`。
- [x] 3.3 `alreadyFailed(entry, failedBefore, hostVersion)` 在宿主版本变化时返回 `false`（允许重试），老格式记忆仍按原规则抑制。验证：单测六种组合（同宿主同版本、换宿主、无宿主字段、有更新版本、git 同 spec、git 换 spec）。
- [x] 3.4 整轮行为：宿主升级后，此前被拒的同一版本重新进入计划并成功。验证：单测预写 `failed-versions.json`（带旧宿主版本）后跑 `run()`，断言 `updates` 与 `applied` 各一项。

## 4. 宿主管理服务晚到

- [x] 4.1 `run()` 开头调用 `refreshManager(state, log)`，`state.manager` 尚未确定时重取一次 `pluginManager`。验证：单测——假的 `hostCtx.get` 首次返回 `undefined`、第二次返回假 manager，断言第二轮之后走的是 manager 通道（安装序列被调用）。

## 5. 文档

- [x] 5.1 `AGENTS.md`「不用系统 pnpm」注明自带 pnpm 版本随客户端变化（NEXT 2.0.22 = 11.8.0，官方 0.2.2-rc.3 = 11.28.5）。验证：读回。
- [x] 5.2 `AGENTS.md`「不手写 profile 清单」改为两条官方通道：宿主管理服务，或宿主自带 CLI（`dsh plugin --profile <name> add <spec>`）。验证：读回。
- [x] 5.3 `README.md` 同步上述两条口径，并补一句无头通道说明。验证：读回。
- [x] 5.4 `项目进度.md` 记录本次修复与未验证项。验证：读回。

## 6. 真实环境验证（需用户授权）

- [x] 6.1 把修好的插件装进真实 `C:\Users\fivez\.dsh` 的 desktop profile。**已完成**：安装目录文件替换后，profile 内 `node_modules/dsh-ever-autoupdater/lib` 四个文件哈希与仓库一致（index `2ec729f42614d099`）；宿主管理服务的 `remove_bundle` 被 pnpm 供应链策略拒绝（`ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`，5 个新发布包在锁定窗口内），并把 bundle 行摘掉，已用同一服务的 `set_bundle(enabled: true)` 恢复；最终依赖 34 个、`dsh.profile.bundles` 39 项含本插件。
- [ ] 6.2 重启宿主后跑一轮，确认三个此前失败的包（`@linxin666/dsh-ssh`、`dsh-better-sidebar`、`dsh-session-manager`）的结果：装上 → 报告 `applied`；仍被宿主拒绝 → 报告里能读到 `installation rejected … requirements …` 原文，且 `failed-versions.json` 有该条记录。**需用户明确授权**。
- [ ] 6.3 确认日志里出现 `the host plugin manager is available — updates go through it from now on`（D5 在真实宿主成立），或如未出现，记录实际取到的值。**需用户授权**（读真实日志，只读）。
- [ ] 6.4 官方 CLI 的 `add` 是否会覆盖已存在依赖（是否需要先卸）：若必须卸载，评估无头通道是否需要补卸旧版步骤。**需用户授权**在真实 profile 上观察。

## 7. 收尾

- [ ] 7.1 `node --check` 四个 lib、`node --test test/`、`openspec validate --all --strict` 全绿后提交。验证：命令输出。
- [ ] 7.2 归档本变更（`openspec archive headless-cli-and-failure-memory -y`），主规范随之更新。验证：`openspec validate --all --strict`。
