# Proposal

## Why

用户把桌面端从社区版 NEXT（2.0.22-next，内核 0.2.2-rc.1）换成官方版 DeepSeek Harness（0.2.2-rc.3）后，一次手动更新三个插件全部失败，报告里的错误只有 `}\r \r Node.js v24.21.0`——既看不出原因，失败也没有被记住，下一轮还会再试一遍。

两处根因：

1. 无头通道找错了文件。`headlessApply()` 用 `resources/app.asar/lib/plugin-cli.js`；那是社区版 NEXT 的布局。官方包 asar 顶层只有 `dsh lib node_modules package.json renderer`，没有这个文件。实跑同一条命令得到 `Error: Cannot find module 'D:\Apps\DeepSeek Harness\resources\app.asar\lib\plugin-cli.js'`，三次安装全部折在这一步，所以错误全是崩溃尾巴。官方包的入口是 `resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js`，用法为 `dsh plugin --profile <name> <pnpm 参数…>`，启动时需要 `--expose-internals` 与 `ELECTRON_RUN_AS_NODE=1`（实跑 `plugin --profile desktop --version` 输出 `11.28.5`，即宿主自带 pnpm）。
2. 无头通道的失败没有归因标记。`run()` 只在 `outcome.blameTarget === true` 时写 `failed-versions.json`，而 `headlessApply()` 的失败返回从不带这个标记（宿主管理服务那条路带）。于是无头通道下失败永远不记忆，每轮重启都重试同一个被拒绝的版本。

顺带一个规范缺口：「失败版本的记忆」只按"有没有更新的版本"决定是否重试。但拒绝往往是对当前宿主版本说的（`requirements {"@deepseek-ai/dsh":">=0.2.2-rc.2"}` 对 rc.1 拒绝，升到 rc.3 后可能就能装），只按版本号记忆会把这类包永久钉死。

## What Changes

- 无头通道按宿主布局择路：先找官方的 `dsh` CLI（`<asar>/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js`，参数 `plugin --profile <name> <action> <spec>`，前缀 `--expose-internals`），找不到再回落到社区版 NEXT 的 `plugin-cli.js`（参数 `<profile> <action> <spec>`）；两者都没有时如实报告"这台安装里没有无头通道"。
- 无头通道成功后核对磁盘上的版本，装上的版本不等于目标版本按失败处理。
- 失败描述从崩溃转储里捞得回原因：丢掉纯符号行，优先取 `ERR_*`、`Error:`、`installation rejected`、`Cannot find module` 这类行，避开成功时也会打印的 `dsh: warning:`；尾部保留最后三行，整体截断 600 字符。
- 无头通道的安装失败与版本核对失败都带归因标记，失败版本因此会被记住。
- 失败记忆记录拒绝它的宿主版本；宿主版本变化后，同一个失败过的版本允许再试一次。老格式（无宿主字段）的记忆仍然有效。
- 宿主管理服务启动早期取不到时，后续轮次重新取一次：拿到了就改走事务式通道（停用 → 卸载 → 安装 → 校验 → 回滚），不再一直用无头通道。

## Capabilities

### New Capabilities

（无）

### Modified Capabilities

- `plugin-update-application`: 「失败版本的记忆」补充两条——无头通道的失败同样记录；记录失败的宿主版本，宿主版本变化后允许重试。

## Non-Goals

- 不改宿主、不改 asar、不改市场代码；只改本仓库。
- 不做"安装前先卸旧版"的无头替代流程：官方 CLI 的 `add` 由宿主自带 pnpm 执行，等价关系留到真实环境验证后再定（见 tasks 第 5 组）。
- 不改自动更新的调度、确认弹窗、设置页交互。
- 不为"命令不可用""进程起不来"这类环境问题写失败记忆——那不是目标版本的错。

## Impact

- 代码：`plugin/dsh-ever-autoupdater/lib/index.js`（`headlessCli`、`headlessApply`、`describeProcessFailure`、`installedVersion`、`refreshManager`、`alreadyFailed`、`run` 的失败记忆写入）。
- 文档：`AGENTS.md` 两条硬约束（宿主自带 pnpm 的版本随客户端变化；装插件只走宿主管理服务或宿主自带 CLI）、`README.md`、`项目进度.md`。
- 依赖的宿主行为：官方包 CLI 路径与参数（`app.asar/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js`）、社区版路径（`app.asar/lib/plugin-cli.js`）。宿主改布局即为失效点，失效时降级为"无头通道不可用"并如实报告，不会静默失败。
- 真实 `desktop` profile：把修好的插件装进去并让三个包真的更新成功会改真实环境、需重启生效，属需用户授权的验证项。
