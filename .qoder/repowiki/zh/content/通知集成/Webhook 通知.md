# Webhook 通知

<cite>
**本文引用的文件**
- [notify/webhook/webhook.go](file://notify/webhook/webhook.go)
- [notify/webhook/webhook_test.go](file://notify/webhook/webhook_test.go)
- [config/notifiers.go](file://config/notifiers.go)
- [config/receiver/receiver.go](file://config/receiver/receiver.go)
- [docs/configuration.md](file://docs/configuration.md)
- [examples/webhook/teams.tmpl](file://examples/webhook/teams.tmpl)
- [examples/webhook/echo.go](file://examples/webhook/echo.go)
- [notify/util.go](file://notify/util.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性](#性能与可靠性)
8. [安全与合规](#安全与合规)
9. [配置示例](#配置示例)
10. [调试与故障排查](#调试与故障排查)
11. [结论](#结论)

## 简介
本文件面向使用 Alertmanager Webhook 通知的用户与运维工程师，系统性说明 Webhook 的配置项、请求体格式、模板系统、重试与超时策略、错误处理、安全与性能优化、以及常见场景的实践建议。内容基于仓库源码与官方文档，确保可追溯与可验证。

## 项目结构
与 Webhook 通知直接相关的关键模块如下：
- 配置模型与默认值：config/notifiers.go
- 接收器构建入口：config/receiver/receiver.go
- Webhook 通知器实现：notify/webhook/webhook.go
- Webhook 工具与重试逻辑：notify/util.go
- 文档与示例：docs/configuration.md、examples/webhook/teams.tmpl、examples/webhook/echo.go
- 单元测试：notify/webhook/webhook_test.go

```mermaid
graph TB
subgraph "配置层"
CFG["WebhookConfig<br/>默认值与校验"]
RCVR["接收器构建<br/>BuildReceiverIntegrations"]
end
subgraph "通知执行层"
WNOTI["Webhook Notifier<br/>Notify/PostJSON/模板渲染"]
RET["Retrier<br/>状态码判定与错误封装"]
HTTP["HTTP 客户端<br/>NewClientWithTracing/PostJSON"]
end
subgraph "示例与文档"
DOC["配置文档<br/>configuration.md"]
TMPL["Teams 模板示例<br/>teams.tmpl"]
ECHO["回显服务示例<br/>echo.go"]
end
CFG --> RCVR
RCVR --> WNOTI
WNOTI --> HTTP
WNOTI --> RET
DOC --> CFG
TMPL --> WNOTI
ECHO --> WNOTI
```

图表来源
- [config/notifiers.go:41-46](file://config/notifiers.go#L41-L46)
- [config/receiver/receiver.go:66-68](file://config/receiver/receiver.go#L66-L68)
- [notify/webhook/webhook.go:44-59](file://notify/webhook/webhook.go#L44-L59)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)
- [docs/configuration.md:1846-1916](file://docs/configuration.md#L1846-L1916)
- [examples/webhook/teams.tmpl:1-54](file://examples/webhook/teams.tmpl#L1-L54)
- [examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)

章节来源
- [config/notifiers.go:41-46](file://config/notifiers.go#L41-L46)
- [config/receiver/receiver.go:66-68](file://config/receiver/receiver.go#L66-L68)
- [notify/webhook/webhook.go:44-59](file://notify/webhook/webhook.go#L44-L59)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)
- [docs/configuration.md:1846-1916](file://docs/configuration.md#L1846-L1916)
- [examples/webhook/teams.tmpl:1-54](file://examples/webhook/teams.tmpl#L1-L54)
- [examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)

## 核心组件
- WebhookConfig：定义 Webhook 接收器的配置项，包括目标 URL 或 URL 文件、HTTP 客户端配置、最大告警数、超时、自定义负载等。
- Notifier：实现 Webhook 通知器，负责组装消息、渲染模板、发送 HTTP 请求、处理响应与重试。
- Retrier：统一的 HTTP 响应处理与重试判定逻辑，支持 2xx 成功、5xx 可重试、以及自定义重试状态码。
- HTTP 客户端：通过 NewClientWithTracing 创建带追踪的 HTTP 客户端，统一注入 User-Agent 头。

章节来源
- [config/notifiers.go:645-685](file://config/notifiers.go#L645-L685)
- [notify/webhook/webhook.go:35-59](file://notify/webhook/webhook.go#L35-L59)
- [notify/util.go:229-259](file://notify/util.go#L229-L259)

## 架构总览
Webhook 通知从接收器配置开始，经由构建函数生成 Notifier 实例；每次触发时，Notifier 会：
- 截断超过阈值的告警数量
- 渲染模板数据为标准 JSON 消息体，或使用自定义 payload
- 解析 URL（支持模板）或从 URL 文件读取
- 发送 POST 请求（application/json）
- 基于状态码进行重试决策与错误封装

```mermaid
sequenceDiagram
participant Rcv as "接收器"
participant NB as "通知构建"
participant N as "Webhook Notifier"
participant H as "HTTP 客户端"
participant S as "外部服务"
Rcv->>NB : "根据配置构建 Notifier"
NB-->>Rcv : "返回 Notifier 实例"
Rcv->>N : "Notify(ctx, alerts...)"
N->>N : "截断告警(MaxAlerts)"
N->>N : "渲染模板/自定义payload"
N->>N : "解析URL(模板或URL文件)"
N->>H : "POST JSON 到目标URL"
H->>S : "发送HTTP请求"
S-->>H : "返回响应"
H-->>N : "响应对象"
N->>N : "Retrier.Check(status, body)"
alt "需要重试"
N-->>Rcv : "标记重试并返回错误"
else "成功"
N-->>Rcv : "完成"
end
```

图表来源
- [config/receiver/receiver.go:66-68](file://config/receiver/receiver.go#L66-L68)
- [notify/webhook/webhook.go:79-154](file://notify/webhook/webhook.go#L79-L154)
- [notify/util.go:69-94](file://notify/util.go#L69-L94)
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

## 组件详解

### 配置项与默认值
- 默认行为：send_resolved 默认开启
- 目标地址：url 与 url_file 二选一
- HTTP 客户端：http_config 支持 Basic Auth、Bearer Token、TLS、自定义头等
- 最大告警数：max_alerts=0 表示不限制
- 超时：timeout=0 表示不强制超时（受调度周期限制）
- 自定义负载：payload 使用 Go 模板，最终需为合法 JSON

章节来源
- [config/notifiers.go:41-46](file://config/notifiers.go#L41-L46)
- [config/notifiers.go:645-685](file://config/notifiers.go#L645-L685)
- [docs/configuration.md:1846-1916](file://docs/configuration.md#L1846-L1916)

### 请求体与模板系统
- 默认消息体字段：版本号、分组键、截断计数、状态、接收器名、公共标签/注解、告警列表等
- 模板渲染：
  - URL 支持模板渲染（如 .GroupLabels/.CommonLabels）
  - 自定义 payload 支持任意 Go 模板结构，最终编码为 JSON
- 示例模板：Microsoft Teams 的 Adaptive Card 模板，展示如何在 payload 中嵌入模板片段

```mermaid
classDiagram
class Message {
+string version
+string groupKey
+uint64 truncatedAlerts
+template.Data
}
class Notifier {
-WebhookConfig conf
-Template tmpl
-http.Client client
-Retrier retrier
+Notify(ctx, alerts) (bool, error)
-renderPayload(data) (bytes.Buffer, error)
}
class Retrier {
+Check(statusCode, body) (bool, error)
}
Notifier --> Message : "构造/编码"
Notifier --> Retrier : "检查状态码"
```

图表来源
- [notify/webhook/webhook.go:61-97](file://notify/webhook/webhook.go#L61-L97)
- [notify/webhook/webhook.go:156-177](file://notify/webhook/webhook.go#L156-L177)
- [notify/util.go:229-259](file://notify/util.go#L229-L259)

章节来源
- [notify/webhook/webhook.go:61-97](file://notify/webhook/webhook.go#L61-L97)
- [notify/webhook/webhook.go:156-177](file://notify/webhook/webhook.go#L156-L177)
- [examples/webhook/teams.tmpl:16-54](file://examples/webhook/teams.tmpl#L16-L54)

### 重试机制与错误处理
- 2xx：成功，不重试
- 5xx 或自定义 RetryCodes：标记重试
- 4xx：失败，不重试（客户端错误）
- 错误信息包含状态码与响应体摘要（可自定义细节函数）
- 超时：若 ctx 超时，错误中会包含原因

```mermaid
flowchart TD
Start(["收到响应"]) --> Is2xx{"状态码/100==2 ?"}
Is2xx --> |是| Success["成功，不重试"]
Is2xx --> |否| Is5xx{"状态码/100==5 或 在自定义重试列表?"}
Is5xx --> |是| Retry["标记重试并返回错误"]
Is5xx --> |否| ClientErr{"状态码/100==4 ?"}
ClientErr --> |是| Fail["失败，不重试"]
ClientErr --> |否| Other["其他，按默认规则"]
Success --> End(["结束"])
Retry --> End
Fail --> End
Other --> End
```

图表来源
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

章节来源
- [notify/util.go:229-259](file://notify/util.go#L229-L259)
- [notify/webhook/webhook.go:149-153](file://notify/webhook/webhook.go#L149-L153)

### 超时设置
- 支持在配置中设置 timeout
- 若设置了超时，内部会基于 context.WithTimeoutCause 注入超时上下文
- 当 ctx 超时时，错误中会包含“已达到配置的 webhook 超时”原因

章节来源
- [notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146)

### 认证与安全
- HTTP 客户端配置支持多种认证方式：
  - Basic Auth：用户名/密码
  - Bearer Token：令牌或令牌文件（二者互斥）
  - TLS、自定义头等
- 密码字段在序列化时会被脱敏输出，避免泄露

章节来源
- [config/notifiers_test.go:301-353](file://config/notifiers_test.go#L301-L353)
- [notify/webhook/webhook.go:46-58](file://notify/webhook/webhook.go#L46-L58)

### URL 解析与模板
- 支持直接配置 URL 或从 URL 文件读取
- URL 支持模板渲染（如 .GroupLabels/.CommonLabels），若渲染为空则报错
- 测试覆盖了 URL 模板渲染、空 URL、错误模板字段等场景

章节来源
- [notify/webhook/webhook.go:112-132](file://notify/webhook/webhook.go#L112-L132)
- [notify/webhook/webhook_test.go:146-230](file://notify/webhook/webhook_test.go#L146-L230)

### 自定义负载与表单/文件上传
- 自定义 payload 支持：
  - 结构体映射（map[string]any）
  - 数组/列表
  - 字符串模板（Go 模板语法）
- 注意：默认发送的是 JSON；若需表单或多部分上传，请结合上游路由或自定义适配器
- 示例：Microsoft Teams 的 Adaptive Card 模板展示了复杂结构的 payload 渲染

章节来源
- [notify/webhook/webhook.go:104-110](file://notify/webhook/webhook.go#L104-L110)
- [notify/webhook/webhook_test.go:297-472](file://notify/webhook/webhook_test.go#L297-L472)
- [examples/webhook/teams.tmpl:16-54](file://examples/webhook/teams.tmpl#L16-L54)

## 依赖关系分析
- 接收器构建：BuildReceiverIntegrations 将 WebhookConfig 映射为 Notifier
- Notifier 依赖：
  - HTTP 客户端：NewClientWithTracing
  - 模板：GetTemplateData、TmplText/TmplHTML
  - 重试：Retrier.Check
- 配置层对 URL 与 URL_FILE 的互斥约束、HTTP 客户端配置的互斥约束（如 Bearer Token 与文件）

```mermaid
graph LR
RCVR["receiver.go"] --> WCONF["WebhookConfig"]
RCVR --> WNOTI["webhook.go: New(...)"]
WNOTI --> HTTP["util.go: NewClientWithTracing/PostJSON"]
WNOTI --> RET["util.go: Retrier.Check"]
WNOTI --> TMPL["模板数据/渲染"]
```

图表来源
- [config/receiver/receiver.go:66-68](file://config/receiver/receiver.go#L66-L68)
- [notify/webhook/webhook.go:44-59](file://notify/webhook/webhook.go#L44-L59)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

章节来源
- [config/receiver/receiver.go:66-68](file://config/receiver/receiver.go#L66-L68)
- [notify/webhook/webhook.go:44-59](file://notify/webhook/webhook.go#L44-L59)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

## 性能与可靠性
- 告警截断：通过 max_alerts 控制单次通知的告警数量，避免过大负载
- 超时控制：timeout 限制单次调用耗时，防止阻塞通知循环
- 连接复用：Drain 保证连接可复用，减少 TCP/TLS 开销
- 重试策略：仅在 5xx 或自定义重试码时重试，降低无效重试
- 用户代理：统一注入 User-Agent，便于下游审计与限流

章节来源
- [notify/webhook/webhook.go:71-77](file://notify/webhook/webhook.go#L71-L77)
- [notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146)
- [notify/util.go:96-101](file://notify/util.go#L96-L101)
- [notify/util.go:39-40](file://notify/util.go#L39-L40)

## 安全与合规
- 敏感信息脱敏：Basic Auth 密码在序列化配置时被隐藏
- URL 脱敏：错误中对 URL 进行脱敏处理
- 认证优先级：http_config 的授权头与专用令牌字段存在互斥与优先级约束
- TLS 与自定义头：通过 http_config 配置，满足合规要求

章节来源
- [config/notifiers_test.go:332-353](file://config/notifiers_test.go#L332-L353)
- [notify/util.go:54-62](file://notify/util.go#L54-L62)
- [notify/webhook/webhook.go:46-58](file://notify/webhook/webhook.go#L46-L58)

## 配置示例
以下示例基于仓库文档与测试用例整理，便于快速落地。

- 基础 Webhook
  - 目标：POST JSON 至固定 URL
  - 关键点：url 与 url_file 二选一；send_resolved 默认开启
  - 参考：[docs/configuration.md:1846-1916](file://docs/configuration.md#L1846-L1916)

- 使用 URL 文件
  - 目标：从文件读取目标 URL，适合动态或敏感配置
  - 关键点：URL 支持模板渲染；测试覆盖了从文件读取与模板渲染
  - 参考：[notify/webhook/webhook_test.go:124-144](file://notify/webhook/webhook_test.go#L124-L144)

- 自定义负载（Teams）
  - 目标：发送 Adaptive Card 结构到 Teams
  - 关键点：payload 为复杂结构，包含多个模板片段
  - 参考：[examples/webhook/teams.tmpl:16-54](file://examples/webhook/teams.tmpl#L16-L54)

- 回显服务
  - 目标：本地回显收到的请求体，便于调试
  - 参考：[examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)

- 超时与重试
  - 目标：限制单次调用耗时；对 5xx 等状态码自动重试
  - 参考：[notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146), [notify/util.go:239-259](file://notify/util.go#L239-L259)

章节来源
- [docs/configuration.md:1846-1916](file://docs/configuration.md#L1846-L1916)
- [notify/webhook/webhook_test.go:124-144](file://notify/webhook/webhook_test.go#L124-L144)
- [examples/webhook/teams.tmpl:16-54](file://examples/webhook/teams.tmpl#L16-L54)
- [examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)
- [notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146)
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

## 调试与故障排查
- 使用回显服务
  - 启动本地 echo 服务，将 webhook url 指向该服务，观察收到的请求体与头部
  - 参考：[examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)

- URL 模板问题
  - 若 URL 渲染为空或模板字段不存在，将导致发送失败
  - 参考：[notify/webhook/webhook_test.go:146-230](file://notify/webhook/webhook_test.go#L146-L230)

- 超时与取消
  - 若 ctx 超时，错误中会包含“已达到配置的 webhook 超时”原因
  - 参考：[notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146)

- 重试与错误详情
  - 4xx 不重试；5xx 或自定义重试码重试；错误信息包含状态码与响应体摘要
  - 参考：[notify/util.go:239-259](file://notify/util.go#L239-L259)

- URL 脱敏
  - 发生错误时，URL 部分会脱敏，避免泄露
  - 参考：[notify/util.go:54-62](file://notify/util.go#L54-L62)

章节来源
- [examples/webhook/echo.go:24-37](file://examples/webhook/echo.go#L24-L37)
- [notify/webhook/webhook_test.go:146-230](file://notify/webhook/webhook_test.go#L146-L230)
- [notify/webhook/webhook.go:134-146](file://notify/webhook/webhook.go#L134-L146)
- [notify/util.go:54-62](file://notify/util.go#L54-L62)
- [notify/util.go:239-259](file://notify/util.go#L239-L259)

## 结论
Alertmanager 的 Webhook 通知以简洁的配置与强大的模板能力为核心，既可满足通用 HTTP 回调，也可通过自定义 payload 承载复杂结构（如 Teams Adaptive Card）。配合统一的重试与超时控制、安全的认证与脱敏策略，可在生产环境中稳定运行。建议在实际部署中：
- 明确 max_alerts 与 timeout，避免单次通知过大或过慢
- 使用 URL 文件或模板管理目标地址与动态参数
- 通过回显服务与日志定位问题，必要时启用更细粒度的重试策略