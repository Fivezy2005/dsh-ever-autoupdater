# Design

## D1 无头通道按宿主布局择路

`headlessCli(execPath, exists)` 在 `<dirname(execPath)>/resources/app.asar` 下按序探测：

| 顺序 | 布局 | 命令文件 | 前缀 | 参数 |
|---|---|---|---|---|
| 1 | 官方桌面端 | `<asar>/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js` | `['--expose-internals']` | `plugin --profile <name> <action> <spec>` |
| 2 | 社区版 NEXT | `<asar>/lib/plugin-cli.js` | `[]` | `<name> <action> <spec>` |

官方路径依据：`resources/runtime/cli/bin/dsh.cmd` 里写的就是 `ELECTRON_RUN_AS_NODE=1 "<app>.exe" --expose-internals "<app>/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js"`；该文件内 `runDesktopCli()` 传 `manageDesktopProfile: true` 并用 `supportDir/primary-runtime/dependencies/pnpm/bin/pnpm.mjs` 作为包管理器，即允许操作 desktop profile 且用宿主自带 pnpm（实跑 `plugin --profile desktop --version` 输出 `11.28.5`）。社区版路径依据：NEXT `app.asar/lib/plugin-cli.js`，参数不带 `plugin` 子命令。

两个候选都没有时返回 `null`，调用方报告"这台安装里没有无头通道"，属环境问题，不写失败记忆。

## D2 成功判定用磁盘版本，而不是退出码

无头通道只做 `add`，宿主不会回报"装上了哪个版本"。所以 npm 源且目标版本是字符串时，命令成功后再读 `node_modules/<name>/package.json` 的版本，等于目标版本才算成功。相等性检查的意义：pnpm 可能因缓存或 lockfile 保持旧版本而返回 0。

## D3 错误文本从崩溃转储里捞得回

失败时的原始输出形如：

```
}
 
Node.js v24.21.0
```

真正的原因（`Error: Cannot find module …`）在更上面，被尾部截断吃掉了。`describeProcessFailure()` 因此：

- 按行 trim，丢掉纯符号行（`/^[}{)\];,]+$/`）；
- stderr 非空优先用 stderr；
- 原因行优先匹配 `/installation rejected|ERR_[A-Z_]+|^(?:Error|error):|Cannot find module|npm error/i`；
- 没有上面这些时才用 `^dsh: ` 开头且不是 `^dsh: warning:` 的行——官方 CLI 在**成功**时也会打印大量 `dsh: warning: Plugin X is incompatible …`，不能当失败原因；
- 输出 `"<原因> — <最后三行>"`，整体截断 600 字符。

## D4 宿主版本参与失败记忆

`failed-versions.json` 每项加 `host` 字段（记录失败时 `report.host.version`）。`alreadyFailed(entry, failedBefore, hostVersion)`：

1. 记忆里有 `host` 且与当前宿主版本不同 → 不算失败，允许重试；
2. npm 源：当前目标版本 ≤ 记忆里的失败版本 → 抑制；
3. git 源：目标 spec 与记忆相同 → 抑制。

没有 `host` 字段的老记忆按原规则处理，避免升级插件后旧记忆失效。

理由：拒绝通常是宿主版本条件（`requirements {"@deepseek-ai/dsh":">=0.2.2-rc.2"}` 对 rc.1 拒绝）。用户从 rc.1 升到 rc.3 后，同一个 0.4.18 可能就能装；只按版本号记忆会把它永久钉死，而新版本可能几周都不发。

## D5 宿主管理服务晚到

`start()` 在组合启动早期调用 `hostCtx.get('pluginManager')`，此时服务可能还没注册（官方宿主确实注册了 `pluginManager`：`@deepseek-ai/dsh-creation-recommendations/lib/types/index.js` 的 `inject` 列表里有它；我们取到 `undefined` 是时机问题，不是不存在）。`refreshManager(state, log)` 在每轮 `run()` 开头重取一次：取到就写回 `state.manager` 并记一条 info 日志，之后走事务式通道（可停用、可卸载、可校验、可回滚），比无头 `add` 强得多。

## D6 风险与回滚

- 风险：官方 CLI 参数若在下一版改形（例如 `plugin` 子命令改名），无头通道会失败。表现是报告里出现 `dsh: ...`/`ERR_*` 原文，不是静默跳过；届时按 `dsh plugin --help` 重新对齐即可。
- 风险：宿主版本字段变化让失败记忆被意外重置一次，代价是多试一个版本，可接受。
- 回滚：本次不改 profile 状态、不改数据格式的读兼容（老记忆仍有效）。要回退代码用 `git revert` 本条提交即可；`failed-versions.json` 可整体删除，下一轮会重建。
