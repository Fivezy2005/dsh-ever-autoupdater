# Spec Delta

## ADDED Requirements

### Requirement: 熔断后的重试
系统 SHALL 在自动更新因存在运行中的 agent 而推迟时，10 分钟后再检查一次，与调度模式无关。

#### Scenario: 仅启动时检查
- **WHEN** 调度模式为仅启动时检查，且启动检查时有 agent 在运行
- **THEN** 系统在 10 分钟后再次检查，直到没有 agent 阻挡

#### Scenario: 手动检查
- **WHEN** 用户手动检查时有 agent 在运行
- **THEN** 不安排重试
