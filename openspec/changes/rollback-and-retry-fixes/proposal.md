# Proposal

## Why

1. git 来源插件的回滚用到未定义的 `SHA`（`6290736` 删掉了定义），安装失败时抛 `ReferenceError`，插件停留在已卸载状态，整轮中断且不写报告。
2. `bundle-in-use` 这类临时故障被记入失败记忆，好版本从此不再尝试。
3. 启动检查遇到运行中的 agent 只报告；`startup-only` 模式下要到下次启动才会再看。
4. git 来源的行里 `version` 是已安装版本，却被当作目标版本写进报告、失败记忆和"跳过"记录。

## What Changes

- 补回 `SHA`；单个包的异常记为该包失败，不中断整轮。
- 临时故障不写失败记忆，旧的此类记录不再抑制。
- 被运行中的 agent 挡下的自动更新，10 分钟后再看一次，任何调度模式都适用。
- git 来源以提交号作为目标版本，装完后的版本号从磁盘读取；设置页把提交号显示为前 7 位。

## Capabilities

### New Capabilities

（无）

### Modified Capabilities

- `plugin-update-application`: 临时故障不记忆；git 来源的版本记录口径。
- `plugin-update-scheduling`: 熔断后的重试。

## Impact

- `lib/index.js`、`lib/client.js`、`test/autoupdater.test.mjs`。
