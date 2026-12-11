# Tasks

## 1. 实现

- [x] 1.1 补回 `SHA`，单包异常不中断整轮。验证：单测 `rollback (git)`、`run: an exception on a package`。
- [x] 1.2 临时故障不记忆。验证：单测 `memory: a temporary failure is not remembered`。
- [x] 1.3 熔断后重试。验证：单测 `scheduler: a retry fires once`、`running agents mark an automatic run as waiting`。
- [x] 1.4 git 来源版本口径。验证：单测 `memory: a git failure`、`applied versions of a git update come from disk`。

## 2. 真实环境

- [ ] 2.1 重启宿主后查看 `last-run.json` 与设置页。
