# Tasks

## 1. 代码

- [x] 1.1 `lib/api.js`：三个路由先过 `connection.requestRejection`；`registerRoutes` 缺少 connection 时抛错、不注册路由。验证：`node --check` 通过。
- [x] 1.2 `lib/index.js`：插件入口同时注入 `webServer` 与 `connection`，并把 connection 传给 `registerRoutes`。验证：`apply` 相关用例通过。

## 2. 测试

- [x] 2.1 假 connection 复刻宿主规则（外站 Origin → 403，未登录 → 401）；新用例断言被拒时设置与跳过版本都不变，同源已登录的总览仍是 200。
- [x] 2.2 新用例：缺少 connection 服务时 `registerRoutes` 抛错，且没有任何路由登记。
- [x] 2.3 `node --test test/`：83 项全部通过（原 81 项 + 新增 2 项）。

## 3. 文档

- [x] 3.1 `README.md` 设置页接口段落改写为「宿主准入 + 仅本机」。
- [x] 3.2 `docs/调研结论.md` 新增第 8 节，记录准入接口与 asar 行号证据，以及不采用路径 B 的理由。

## 4. 待完成（需要用户授权或确认）

- [ ] 4.1 在真实 DSH 中重启后验证：设置页能打开、接口正常；再从外站页面发起跨站请求，确认被 403/401 拒绝。触碰真实 `desktop` profile 前需用户授权。
- [ ] 4.2 提交并推送到 `Fivezy2005/dsh-ever-autoupdater`（需用户确认）。
- [ ] 4.3 向 `awesome-dsh-plugin` 提 PR，撤掉清单里的 HTTP 路由风险提示（需用户确认）。
- [ ] 4.4 4.1 通过后，把本变更归档到 `openspec/changes/archive/`，并把 delta 合并进 `openspec/specs/plugin-update-panel/spec.md`。归档前 `openspec` CLI 需先安装（本机当前不在 PATH）。
