# panel-applied-notice 增量规范

## ADDED Requirements

### Requirement: 更新完成的短暂提示 Completion notice

The updater SHALL announce a run that installed at least one plugin with a notice shown in a frame-wide floating layer outside the settings page, SHALL state whether a restart is needed for the new code to load, SHALL let the notice disappear on its own after three seconds, and SHALL announce each run at most once.

#### Scenario: 装好但需重启
- **WHEN** a run finishes and installed plugins reported that a restart is required
- **THEN** a small notice outside the settings page reads 「已装好 N 个插件，请重启后生效」 and disappears after three seconds without any user action

#### Scenario: 宿主已热加载
- **WHEN** the same happens but the host applied the new code without a restart
- **THEN** the notice reads 「已装好 N 个插件，已即时生效」

#### Scenario: 不打开设置页也能看到
- **WHEN** the app is open on any page and a background run finishes with installed plugins
- **THEN** the notice appears over that page, not only inside the settings section

#### Scenario: 打开应用不重播旧结果
- **WHEN** the app starts and the stored report already contains installed plugins from an earlier run
- **THEN** no notice is shown for that stored run

#### Scenario: 同一轮只提示一次
- **WHEN** the updater keeps polling after a notice was shown
- **THEN** the same run is not announced again

#### Scenario: 没有安装任何插件
- **WHEN** a run finished with no installed plugins
- **THEN** no notice is shown

#### Scenario: 手动更新不弹提示
- **WHEN** the user starts an update from the section and it finishes
- **THEN** no floating notice appears; the result is only in the section's own history

### Requirement: 设置页不承担提示 Settings page carries no notice bar

The settings section SHALL keep its layout for status, pending updates, settings and history, and SHALL route its own short messages to the same frame-wide layer instead of drawing a notice bar of its own.

#### Scenario: 设置页无提示条
- **WHEN** the user opens the section
- **THEN** no notice bar appears; a single plain line under the header carries only what the user's own click produced (working, saved, refused)

#### Scenario: 设置页里的消息照样可见
- **WHEN** saving settings fails or an update request is refused
- **THEN** the message appears in the frame-wide notice instead of inside the section

### Requirement: 重启标记的如实上报 Restart flag reporting

The updater SHALL record for every installed plugin whether the host asked for a restart, and SHALL treat `restart-required` as a successful installation rather than a failure.

#### Scenario: 宿主返回 restart-required
- **WHEN** the host answers an installation with `restart-required`
- **THEN** the entry is reported as applied with `restartRequired: true` and nothing is rolled back

#### Scenario: 宿主直接生效
- **WHEN** the host answers with `applied`
- **THEN** the entry is reported as applied with `restartRequired: false`
