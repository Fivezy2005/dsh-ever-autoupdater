# 设计：更新完成提示、重启标记与宿主的更新操作

## D1 透出宿主的 restart-required

宿主的 `pluginManager.installBundle` 在装完后会调 `hmr.reconcileProfile()`（`D:\Apps\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-plugin-manager\lib\index.js:3322`）合并"待重启"清单；有 HMR 服务时默认 `application: "applied"`（:3354），HMR 报出待重启原因时改写成 `application: "restart-required"`（:3362）。也就是：宿主自己能热换的插件当场生效，换不了的会明确说"要重启"。

更新器原来只用 `result.application === 'failed'` 判断失败（`lib/index.js` 的 `failed()`），`restart-required` 被当普通成功，返回值里没有重启信息，报告里 `restartRequired` 恒为 `false`。

实现：`applyUpdate` 成功返回改为 `{ ok: true, action: 'reinstall', restartRequired: installed?.application === 'restart-required' }`。`restart-required` 仍是成功（文件已落盘、版本已核对），不触发回滚。无头通道（`headlessApply`）本来就返回 `restartRequired: true`。

## D2 提示放哪儿：`shell.overlay`，不在设置页里

`dsh-cordis-client-runner/lib/client.js` 的槽位契约里，`shell.overlay` 是 `kind: list`、`scope: root`——"Frame-wide floating layer, above every column and outside their scroll containers"，且"the layer itself is click-through — entries opt back into pointer events"。这正是通知该待的地方：任何页面都看得见，不挡操作。

排除掉的选项：`shell.bottom` 是 single/root 且占版面高度（会挤压三栏）；`shell.leading` 是左上角单座；`workspace.toast` 是 keyed 槽，只有 owner（工作区）派发对应 key 才渲染。

实现：`client.js` 注册两个槽——`settings.section`（页面本体）与 `shell.overlay`（`id: 'dsh-ever-autoupdater-notice'`，自有 id 所以不替换已存在的条目）。浮层自己建 `.dau-layer`（`position:fixed` 右下角、`pointer-events:none`）与 `.dau-note`（卡片，`role="status"`），3 秒后清空并 `hidden`。

设置页因此不再有自己的提示条：页面内的 `say()` 改为 `publish()`，把消息交给浮层，避免两个座位显示同一件事。

## D3 谁在轮询

浮层挂载即轮询 `overview`（15 秒一次，与设置页同频），拿 `lastRun.at` 去重：第一次只记录（打开应用不重播旧结果），之后 `at` 变了且 `applied` 非空才提示，同一轮只提示一次。读接口失败静默——设置页会报读失败，浮层不重复叫。

## D4 用宿主的 `updateBundle`，别自己卸

实测（2026-11-15T16:00:29Z 那轮）：`billion-context`、`stratagate-dsh` 都失败在 `remove failed: bundle-in-use`。宿主的 `removeBundle` 在 `plugin-manager/lib/index.js:134032` 处，对仍被 loader 条目占用的 bundle 直接抛 `ManagementFailure("bundle-in-use")`——插件正在跑就卸不掉，而我们的序列是"停用 → 卸载 → 安装"。

宿主本来就提供 `updateBundle(name, version, options)`（同文件 `:111053` 起的 JSDoc 与实现）：有 HMR 时先卸旧并在失败时自动装回，没有 HMR 时覆盖安装并回报 `restart-required`；git 源要求传入 pinned spec。

实现：`applyUpdate` 在 npm 且目标版本是精确版本时优先调 `manager.updateBundle(name, version)`，按 `updated.result.application` 归类；没有 `result`（宿主没答）时 warn 并退回原来的手动序列；git 源仍走手动序列（`updateBundle` 对 git 要求 pinned spec，属另一件事）。

## D5 不改动的东西

- 不自动重启宿主：会打断用户正在进行的会话。
- 不发系统通知：通知属宿主能力，插件不越界。
- 不缩短 `startupDelayMs`（默认 45 秒）：即使改成 0，"装完之后当前进程仍是旧代码"这一点不变。
- 不改市场的失败记忆策略：`dsh-plugin-mobile-gateway` 仍按"同一目标版本失败过就不再重试"跳过，用户可在面板里清掉黑名单。

## 风险与回滚

- `updateBundle` 语义依赖宿主版本：宿主没有该方法时自动退回旧序列（有单测覆盖），不需要降级插件。
- 误报"已即时生效"：只在宿主确实返回 `applied` 时这样提示。
- 提示刷屏：每轮最多一次、3 秒自动消失；浮层 `pointer-events:none`，不会挡住任何点击。
- 回滚：删掉 `mountNotice`/`shell.overlay` 注册与 `updateBundle` 分支即可恢复旧行为，无数据迁移、无配置变更。
