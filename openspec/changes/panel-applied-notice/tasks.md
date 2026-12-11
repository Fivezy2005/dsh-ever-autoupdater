# Tasks

## 1. 重启标记

- [x] 1.1 `lib/index.js` 的 `applyUpdate` 成功返回带 `restartRequired`（宿主 `application === 'restart-required'` 时为真），仍算成功、不回滚。验证：单测 `apply: restart-required from the manager survives as restartRequired`。
- [x] 1.2 报告沿用既有字段 `applied[].restartRequired`，不再恒为 `false`。验证：同上 + `run()` 未改。

## 2. 浮层提示

- [x] 2.1 `lib/client.js` 注册 `shell.overlay`（`id: 'dsh-ever-autoupdater-notice'`），浮层右下角、`pointer-events:none`、点击穿透。验证：单测 `client: apply seats the settings section and the frame-wide notice layer, and removes both`。
- [x] 2.2 浮层自己轮询 `overview`，`lastRun.at` 去重：首轮只记录、`applied` 非空才提示、同一轮只提示一次。验证：单测 `client: the floating notice reports a finished run for three seconds — once`。
- [x] 2.3 文案按是否需重启二选一（中英各一套），3 秒自动消失。验证：两条单测分别匹配「请重启后生效」「已即时生效」，定时器断言 3000 ms。
- [x] 2.4 设置页去掉自带提示条，页面消息改走浮层。验证：单测 `client: the settings page has no notice bar of its own`。

## 3. 用宿主的更新操作

- [x] 3.1 `applyUpdate` 在 npm 源且目标为精确版本时优先调 `manager.updateBundle`，按 `applied` / `restart-required` / `failed` / `cancelled` 归类；没有 `result` 时退回手动序列。验证：三条单测（成功带重启标记、拒绝记为失败并 blameTarget、取消不 blameTarget）。
- [x] 3.2 git 源仍走"记录状态 → 停用 → 卸载 → 安装 → 校验"。验证：既有 apply 单测未改且通过。

## 4. 文档

- [x] 4.1 `README.md`：设置页那一节改为主界面浮层提示；补一条"优先用宿主更新操作"。验证：读回。
- [x] 4.2 `项目进度.md` 记录本次改动与真机证据。验证：读回。

## 5. 收尾

- [x] 5.1 `node --check`、`node --test test/`（71 项）、`openspec validate --all --strict` 全绿。验证：命令输出。
- [ ] 5.2 装进真实 `desktop` profile 并重启宿主看浮层。**需用户明确授权**。
- [ ] 5.3 归档本变更。
