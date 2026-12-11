# Spec Delta

## ADDED Requirements

### Requirement: 临时故障不记入失败记忆
系统 SHALL NOT 把与目标版本无关的临时故障（包正在使用、网络或磁盘错误、发布时间过新）记入失败记忆。

#### Scenario: 包正在使用
- **WHEN** 更新因 `bundle-in-use` 失败
- **THEN** 失败如实写进报告，下一轮仍会尝试同一版本

### Requirement: git 来源的版本记录
系统 SHALL 以目标提交号记录 git 来源包的待更新与失败版本，并以安装后磁盘上的版本号记录结果。

#### Scenario: git 来源安装失败
- **WHEN** git 来源包安装失败且原提交号已知
- **THEN** 系统装回原提交，并以目标提交号记入失败记忆
