# plugin-update-application 增量规范

## MODIFIED Requirements

### Requirement: 更新的执行序列
系统 SHALL 优先用宿主自带的更新操作应用 npm 源的目标版本；该操作不可用时（宿主未提供、git 源或其他来源）才按固定顺序执行：记录原状态 → 停用 → 卸载 → 安装 → 校验。

#### Scenario: 正常更新
- **WHEN** 一个已安装的插件存在可用更新
- **THEN** 系统应用目标版本、校验装上的版本与启用状态，并按宿主回报的 `applied` / `restart-required` 归类结果

#### Scenario: 安装前必须先卸载
- **WHEN** 系统退回到手动序列（宿主没有更新操作，或目标来自 git 源）
- **THEN** 系统先完成卸载再执行安装，不会以覆盖安装的方式直接安装新版本

#### Scenario: 宿主提供更新操作
- **WHEN** 待更新包来自 npm，且宿主插件管理器提供 `updateBundle`
- **THEN** 系统调用该操作应用目标版本，不自行停用或卸载

#### Scenario: 宿主拒绝更新
- **WHEN** 宿主更新操作返回 `failed`
- **THEN** 该项记为失败、原因取宿主的错误文本，并把目标版本记为失败版本以免每轮重试

#### Scenario: 手动更新重试失败过的版本
- **WHEN** the user asks for an update by hand and the target version is on the failed-version list
- **THEN** the updater tries that version once more; automatic runs keep skipping it

#### Scenario: 卸载失败但包已被移除
- **WHEN** the host answers a removal with a failure while the package is no longer in the profile
- **THEN** the updater installs the previous version back and says so in the error text

#### Scenario: 用户取消
- **WHEN** 宿主更新操作返回 `cancelled`
- **THEN** 该项记为失败但不把目标版本记为失败版本，下次运行仍可重试
