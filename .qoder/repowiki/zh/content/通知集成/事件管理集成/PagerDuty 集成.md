# PagerDuty 集成

<cite>
**本文档引用的文件**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [pagerduty_test.go](file://notify/pagerduty/pagerduty_test.go)
- [notifiers.go](file://config/notifiers.go)
- [notifiers_test.go](file://config/notifiers_test.go)
- [default.tmpl](file://template/default.tmpl)
- [integrations.md](file://docs/integrations.md)
- [conf.good.yml](file://config/testdata/conf.good.yml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向需要在 Alertmanager 中集成 PagerDuty 的用户与工程师，系统性说明 v1 与 v2 事件 API 的集成方式、认证与密钥配置、事件触发与解决流程、事件负载结构与字段映射、事件详情模板系统、图片与链接附件、API 超时与重试机制、事件大小限制与字符截断策略、错误详情提取、故障排查与性能优化建议等。

## 项目结构
PagerDuty 集成位于通知器子系统中，核心实现位于通知器目录，配置定义与校验位于配置模块，模板系统提供默认模板，文档与示例位于相应位置。

```mermaid
graph TB
subgraph "通知器层"
PD["PagerDuty 通知器<br/>notify/pagerduty/pagerduty.go"]
end
subgraph "配置层"
CFG["PagerDuty 配置定义<br/>config/notifiers.go"]
TESTCFG["配置校验测试<br/>config/notifiers_test.go"]
end
subgraph "模板层"
TPL["默认模板<br/>template/default.tmpl"]
end
subgraph "文档与示例"
DOC["集成索引文档<br/>docs/integrations.md"]
EX["配置示例<br/>config/testdata/conf.good.yml"]
end
PD --> CFG
PD --> TPL
CFG --> TESTCFG
DOC --> CFG
EX --> CFG
```

**图表来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)
- [notifiers_test.go](file://config/notifiers_test.go)
- [default.tmpl](file://template/default.tmpl)
- [integrations.md](file://docs/integrations.md)
- [conf.good.yml](file://config/testdata/conf.good.yml)

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)
- [default.tmpl](file://template/default.tmpl)
- [integrations.md](file://docs/integrations.md)
- [conf.good.yml](file://config/testdata/conf.good.yml)

## 核心组件
- 通知器 Notifier：负责根据配置生成事件消息、执行模板渲染、发送到 PagerDuty v1 或 v2 API，并处理重试与错误。
- 配置 PagerdutyConfig：定义服务密钥/路由密钥、描述、详情、图片、链接、源、严重级别、分类、组件、分组、超时等字段及校验规则。
- 模板系统：提供默认模板键值，用于填充描述、客户端、客户端链接、实例列表等。
- 测试用例：覆盖密钥读取、模板渲染、事件大小截断、超时控制、重试逻辑、错误详情提取等场景。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)
- [default.tmpl](file://template/default.tmpl)
- [pagerduty_test.go](file://notify/pagerduty/pagerduty_test.go)

## 架构总览
PagerDuty 集成采用“配置驱动 + 模板渲染 + HTTP 客户端”的模式。通知器根据告警状态选择事件类型（触发/解决），渲染模板与详情，构造事件负载，按 API 版本调用不同端点，并通过内置重试器处理响应码与错误详情。

```mermaid
sequenceDiagram
participant AM as "Alertmanager"
participant PD as "PagerDuty 通知器"
participant TPL as "模板系统"
participant HTTP as "HTTP 客户端"
participant API as "PagerDuty API"
AM->>PD : 触发通知(带告警数据)
PD->>PD : 提取分组键/判断事件类型
PD->>TPL : 渲染描述/客户端/链接/图片/详情
TPL-->>PD : 渲染结果
PD->>PD : 构造事件负载(含限长/截断)
PD->>HTTP : 发送 JSON 请求
HTTP->>API : POST 到 v1 或 v2 端点
API-->>HTTP : 返回状态码/错误体
HTTP-->>PD : 响应
PD->>PD : 根据状态码决定是否重试/提取错误详情
PD-->>AM : 返回是否重试与错误
```

**图表来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [default.tmpl](file://template/default.tmpl)

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

## 详细组件分析

### 1) 配置与认证
- v1 使用 Service Key，v2 使用 Routing Key；两者均支持直接配置或从文件读取。
- URL 字段仅在 v2 使用；v1 固定使用官方事件端点。
- 支持 HTTP 客户端配置（代理、TLS、认证等）。
- 默认行为：若未显式设置严重级别，v2 默认为 error；源字段兼容旧版 client 字段。

关键配置项与默认值：
- service_key / service_key_file：v1 密钥
- routing_key / routing_key_file：v2 路由密钥
- url：v2 API 地址（默认官方端点）
- description / client / client_url：描述、客户端、客户端链接
- details：事件详情映射，支持嵌套模板
- images / links：图片与链接附件
- source / severity / class / component / group：事件载荷字段
- timeout：请求超时时间

校验规则：
- 必须至少配置一个密钥（service_key 或 routing_key，且二选一文件形式）
- 同时配置明文与文件形式会报错
- 默认详情集合包含 firing/resolved/num_firing/num_resolved

**章节来源**
- [notifiers.go](file://config/notifiers.go)
- [notifiers_test.go](file://config/notifiers_test.go)
- [conf.good.yml](file://config/testdata/conf.good.yml)

### 2) 事件工作流：触发与解决
- 事件类型：触发（trigger）/解决（resolve），依据告警状态自动判定。
- dedup_key/incident_key：使用分组键哈希，确保去重与关联。
- v1：使用 service_key 与 event_type；可附加 client/client_url。
- v2：使用 routing_key 与 event_action；payload 包含 summary/source/severity/class/component/group/custom_details。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

### 3) 事件负载结构与字段映射
- v1 共享结构：routing_key/service_key、dedup_key/incident_key、event_type/event_action、description、details、client/client_url。
- v2 共享结构：images、links。
- payload 结构（v2）：summary、source、severity、timestamp、class、component、group、custom_details。

字段来源与模板：
- description、client、client_url、source、severity、class、component、group、custom_details 均来自模板渲染。
- images/src、images/href、links/href、links/text 来自模板渲染，空 src/href 将被忽略。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

### 4) 事件详情模板系统
- 默认模板键：
  - pagerduty.default.description：基于主题与标签生成描述
  - pagerduty.default.client：Alertmanager 名称
  - pagerduty.default.clientURL：Alertmanager 外部 URL + 接收器参数
  - pagerduty.default.instances：告警列表文本格式
- details 支持任意嵌套结构，键值通过模板渲染，渲染失败将导致通知失败。
- 默认详情集合：firing/resolved/num_firing/num_resolved，若未显式配置则自动注入。

**章节来源**
- [default.tmpl](file://template/default.tmpl)
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

### 5) 图像与链接附件
- images：src 必填；alt/href 可选；空 src 将被丢弃。
- links：href 必填；text 可选；空 href 将被丢弃。
- 所有字段均支持模板渲染。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

### 6) API 认证方式
- v1：通过 service_key 或 service_key_file 指定密钥。
- v2：通过 routing_key 或 routing_key_file 指定密钥。
- HTTP 客户端支持代理、TLS、Basic/Digest/Token 等认证方式（由通用 HTTP 配置提供）。

注意：仓库未实现专用 API Key 方案；如需 API Key，请通过 HTTP 客户端配置或上游网关/代理实现。

**章节来源**
- [notifiers.go](file://config/notifiers.go)
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

### 7) 超时与重试机制
- 超时：可通过配置项 timeout 设置最大请求时间；达到超时将返回错误并标记可重试。
- 重试：
  - v1：对 403（速率限制）进行重试
  - v2：对 429（速率限制）进行重试
- 错误详情提取：当状态码为 400 且存在响应体时，解析 message 与 errors 并拼接为可读错误详情。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [pagerduty_test.go](file://notify/pagerduty/pagerduty_test.go)

### 8) 事件大小限制与字符截断
- 事件上限：512 KB
- 截断策略：
  - v1：当事件超过上限时，移除 details 并写入提示信息
  - v2：当事件超过上限时，移除 payload.custom_details 并写入提示信息
- 描述长度限制：
  - v1：描述最多 1024 个字符（按 Unicode 码点）
  - v2：summary 最多 1024 个字符（按 Unicode 码点）

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [pagerduty_test.go](file://notify/pagerduty/pagerduty_test.go)

### 9) 事件优先级、服务映射与 Escalation Policies
- 优先级（严重级别）：v2 支持 severity 字段，默认 error；可通过模板动态设置。
- 服务映射：通过 routing_key 映射到特定服务。
- Escalation Policies：通过 PagerDuty 路由与服务侧策略配置，不在 Alertmanager 内部直接设置。

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)

### 10) 事件触发与解决流程（代码级）
```mermaid
flowchart TD
Start(["开始"]) --> Extract["提取分组键<br/>判断事件类型(触发/解决)"]
Extract --> Render["渲染模板<br/>描述/客户端/附件/详情"]
Render --> Build["构造事件负载<br/>v1/v2 字段映射"]
Build --> SizeCheck{"事件大小是否超过 512KB?"}
SizeCheck --> |是| Truncate["移除 details/custom_details 并写入提示"]
SizeCheck --> |否| Encode["编码 JSON"]
Truncate --> Encode
Encode --> Send["发送 HTTP 请求"]
Send --> Resp{"响应状态码"}
Resp --> |可重试| Retry["重试/记录错误详情"]
Resp --> |不可重试| Done["完成"]
Retry --> Done
```

**图表来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)

## 依赖分析
- 组件耦合：
  - 通知器依赖配置模块提供的结构与校验
  - 通知器依赖模板系统进行渲染
  - 通知器依赖通用 HTTP 客户端与重试器
- 外部依赖：
  - PagerDuty v1/v2 事件 API
  - Prometheus 模板引擎（DeepCopyWithTemplate 等）

```mermaid
graph LR
PD["PagerDuty 通知器"] --> CFG["PagerDuty 配置"]
PD --> TPL["模板系统"]
PD --> HTTP["HTTP 客户端"]
PD --> RET["重试器"]
CFG --> VALID["配置校验"]
TPL --> DEF["默认模板"]
```

**图表来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)
- [default.tmpl](file://template/default.tmpl)

**章节来源**
- [pagerduty.go](file://notify/pagerduty/pagerduty.go)
- [notifiers.go](file://config/notifiers.go)

## 性能考虑
- 控制事件大小：避免在 details/custom_details 中放入过大的结构化数据；必要时拆分为外部链接。
- 合理设置超时：根据网络与下游延迟设置 timeout，避免长时间阻塞。
- 减少模板复杂度：避免在模板中执行昂贵操作，尽量使用内置函数与简单表达式。
- 使用 v2 API：v2 在字段与结构上更清晰，便于扩展与维护。
- 合理分组与去重：利用分组键与 dedup_key 减少重复事件。

[本节为通用指导，无需具体文件分析]

## 故障排查指南
常见问题与定位要点：
- 缺少密钥或同时配置明文与文件：检查配置校验错误
- 模板渲染失败：查看模板错误信息，确认语法正确
- 事件过大被截断：检查 details/custom_details 大小，必要时精简
- 超时：调整 timeout 或优化网络
- 400 错误：启用错误详情提取，查看 message 与 errors
- v1/v2 行为差异：确认使用的 API 版本与字段映射

参考测试用例：
- 密钥读取与脱敏
- 模板渲染与嵌套详情
- 事件大小截断
- 超时控制
- 重试逻辑
- 错误详情提取

**章节来源**
- [pagerduty_test.go](file://notify/pagerduty/pagerduty_test.go)
- [notifiers_test.go](file://config/notifiers_test.go)

## 结论
Alertmanager 对 PagerDuty 的集成提供了完善的配置、模板与错误处理能力。通过 v1/v2 双栈支持、严格的事件大小与字符长度限制、可配置的超时与重试、以及详尽的测试覆盖，能够满足生产环境的稳定性与可观测性需求。建议在实际部署中结合自身服务与策略，合理配置密钥、模板与超时，并持续监控错误详情与重试行为。

[本节为总结，无需具体文件分析]

## 附录

### A. 配置项速查表
- v1：service_key / service_key_file
- v2：routing_key / routing_key_file / url
- 通用：description / client / client_url / details / images / links / source / severity / class / component / group / timeout
- 默认模板键：pagerduty.default.*

**章节来源**
- [notifiers.go](file://config/notifiers.go)
- [default.tmpl](file://template/default.tmpl)

### B. 示例配置片段
- 在接收器中配置 PagerDuty（示例来自配置样例文件）
  - routing_key：用于 v2
  - 可选：service_key（用于 v1）

**章节来源**
- [conf.good.yml](file://config/testdata/conf.good.yml)

### C. 文档与参考
- 集成索引文档中包含 PagerDuty 的 API 参考链接

**章节来源**
- [integrations.md](file://docs/integrations.md)