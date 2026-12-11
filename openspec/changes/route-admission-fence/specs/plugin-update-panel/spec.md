## MODIFIED Requirements

### Requirement: 本机接口 Local-only endpoints

The updater SHALL expose an overview endpoint, a settings endpoint and an action endpoint under `/api/dsh-ever-autoupdater/`. Every request SHALL pass the host's connection admission (Host/Origin fence and DSH login) and SHALL come from the loopback address; a request that fails a check SHALL be answered without reading or changing anything. When the host provides no connection service, the endpoints SHALL NOT be registered.

#### Scenario: 本机请求总览
- **WHEN** a loopback client signed in to DSH requests the overview
- **THEN** the response contains the host version, the last and next check times, the running agents, the pending updates, the effective settings and the last run report

#### Scenario: 非本机请求被拒绝
- **WHEN** a request arrives from a non-loopback address
- **THEN** the response is 403 and no state is read or written

#### Scenario: 其他网页或未登录的请求被拒绝
- **WHEN** a request carries an Origin other than DSH's own, or carries no DSH login
- **THEN** the response is 403 for the foreign Origin or 401 for the missing login, and no state is read or written

#### Scenario: 宿主没有连接服务
- **WHEN** the host provides no connection service
- **THEN** no endpoint is registered and the settings panel is absent, while automatic updates keep running
