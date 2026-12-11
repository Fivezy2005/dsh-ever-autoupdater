# Proposal

## Why

PR `awesome-dsh-plugin/awesome-dsh-plugin#22356` 已被合入。维护者复核时指出：更新器的设置页接口（`/api/dsh-ever-autoupdater/*`）通过 `webServer.register` 注册，却没有接入 DSH 宿主的准入层（`ctx.connection.requestRejection(req)`），只靠 `socket.remoteAddress` 判断回环地址。

浏览器里打开的任意网页，发往本机端口的请求来源地址同样是 127.0.0.1，所以回环检查拦不住它们。网页无法读到返回内容，但可以让浏览器触发"检查、更新、改设置、跳过版本"，而且操作会真的执行。上游清单已在描述末尾加了风险提示，需要本仓库修复后才能撤掉。

## What Changes

- 三个路由在任何处理之前先调用宿主的 `connection.requestRejection(req)`：Host/Origin 不合法返回 403，未登录 DSH 返回 401；通过后才继续原有的回环与请求方法检查。
- 插件入口同时注入 `webServer` 与 `connection`。宿主没有 `connection` 服务时不注册任何路由：设置页不出现，自动更新本身照常运行。
- 不修改 `engines.dsh`。替代方案"限定为 `>=0.2.3` 并声明路由 `auth: "required"`"不采用，原因见 `docs/调研结论.md` 第 8 节：当前安装的宿主 0.2.2-rc.5 的 `WebRoute` 没有 `auth` 字段，而且限定 `>=0.2.3` 会让插件在现有宿主上无法安装。

## Capabilities

### Modified Capabilities

- `plugin-update-panel`：「本机接口」需求增加宿主准入校验，并规定宿主缺少连接服务时不注册路由。

## Non-Goals

- 不改用 `connection.fetch.register`（另一种可行写法），本次只做最小改动。
- 不改自动更新的检测、安装、回滚流程，不改 `engines.dsh`。
- 不在真实 `desktop` profile 上安装新版（触碰该 profile 需用户明确授权）。
- 不修改 `awesome-dsh-plugin` 清单，撤掉风险提示需另开 PR，待用户确认。
