# Slack 集成

<cite>
**本文引用的文件**
- [notify/slack/slack.go](file://notify/slack/slack.go)
- [notify/slack/slack_test.go](file://notify/slack/slack_test.go)
- [config/notifiers.go](file://config/notifiers.go)
- [config/config.go](file://config/config.go)
- [config/receiver/receiver.go](file://config/receiver/receiver.go)
- [config/testdata/conf.slack-default-app-token.yml](file://config/testdata/conf.slack-default-app-token.yml)
- [config/testdata/conf.slack-both-file-and-token.yml](file://config/testdata/conf.slack-both-file-and-token.yml)
- [config/testdata/conf.slack-both-file-and-url.yml](file://config/testdata/conf.slack-both-file-and-url.yml)
- [config/testdata/conf.slack-both-url-and-token.yml](file://config/testdata/conf.slack-both-url-and-token.yml)
- [config/testdata/conf.slack-default-api-url-file.yml](file://config/testdata/conf.slack-default-api-url-file.yml)
- [config/testdata/conf.slack-no-api-url-or-token.yml](file://config/testdata/conf.slack-no-api-url-or-token.yml)
- [config/testdata/conf.slack-update-message-and-webhook.yml](file://config/testdata/conf.slack-update-message-and-webhook.yml)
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
本文件面向在 Alertmanager 中集成 Slack 的工程与运维人员，系统性说明 Slack 通知的配置方式、认证与权限、API 使用方法、富文本与附件、交互式组件（按钮、菜单）、消息模板、线程更新与通知日志集成，以及错误处理、速率限制与最佳实践。

## 项目结构
Slack 集成由以下关键模块组成：
- 配置层：定义全局与接收器级别的 Slack 配置项，支持 App Token 与 Webhook URL 两种模式，并提供校验与合并逻辑。
- 构建层：根据接收器配置实例化具体的 Slack 通知器。
- 通知层：负责渲染模板、构造请求体、调用 Slack API、解析响应、记录线程信息与重试策略。

```mermaid
graph TB
subgraph "配置层"
CFG["config/config.go<br/>全局与接收器配置合并/校验"]
NOTI["config/notifiers.go<br/>SlackConfig 结构定义"]
RCVR["config/receiver/receiver.go<br/>构建接收器集成"]
end
subgraph "通知层"
SLACK["notify/slack/slack.go<br/>Notifier 实现与 API 调用"]
TESTS["notify/slack/slack_test.go<br/>行为与错误处理测试"]
end
CFG --> RCVR
RCVR --> SLACK
NOTI --> CFG
TESTS --> SLACK
```

**图表来源**
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/receiver/receiver.go:81-83](file://config/receiver/receiver.go#L81-L83)
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)

**章节来源**
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/receiver/receiver.go:81-83](file://config/receiver/receiver.go#L81-L83)
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)

## 核心组件
- Notifier：封装 Slack 通知器，负责模板渲染、请求构造、API 调用、响应解析与重试。
- SlackConfig：接收器级配置，支持 App Token、App URL、API URL、API URL 文件、Webhook URL、消息文本、富文本字段与交互式动作等。
- 全局配置：提供默认 App URL、App Token 与 API URL 的全局默认值与合并策略。

关键职责与特性：
- 支持 App Token 模式与 Webhook URL 模式；当使用 App Token 时自动注入 Authorization 头并覆盖 API URL。
- 支持消息文本与附件混合发送；可配置 mrkdwn_in 控制 Markdown 渲染范围。
- 支持字段（fields）与动作（actions）；字段支持短字段布局；动作支持确认框。
- 支持线程消息更新：通过通知日志存储上次发送的 threadTs 与 channelId，后续更新使用 chat.update。
- 统一错误分类与重试：基于状态码分类为客户端/服务端错误，结合 Retrier 判定是否重试。

**章节来源**
- [notify/slack/slack.go:39-65](file://notify/slack/slack.go#L39-L65)
- [notify/slack/slack.go:67-94](file://notify/slack/slack.go#L67-L94)
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)
- [config/config.go:814-818](file://config/config.go#L814-L818)

## 架构总览
下图展示从接收器到 Slack API 的调用链路，包括 App Token 与 Webhook 两种路径，以及线程更新流程。

```mermaid
sequenceDiagram
participant Route as "路由"
participant Recv as "接收器"
participant Slack as "Slack Notifier"
participant Store as "通知日志(NFLOG)"
participant API as "Slack API"
Route->>Recv : 匹配告警组
Recv->>Slack : Notify(alerts)
Slack->>Slack : 渲染模板/构造请求体
alt 使用 App Token
Slack->>API : chat.postMessage 或 chat.update
else 使用 Webhook URL
Slack->>API : POST Incoming Webhook
end
API-->>Slack : 响应(JSON/纯文本)
Slack->>Store : 存储 threadTs/channelId(如适用)
Slack-->>Recv : 返回(是否重试/错误原因)
```

**图表来源**
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)
- [config/config.go:395-431](file://config/config.go#L395-L431)

## 详细组件分析

### Slack 通知器（Notifier）
- 初始化：创建 HTTP 客户端、Retrier、模板与日志。
- Notify 流程：
  - 提取分组键，准备模板数据。
  - 渲染标题、正文、预文本、附件等字段。
  - 处理字段与动作：支持短字段布局与确认框。
  - 决定 API URL：优先使用配置的 API URL，否则读取 API URL 文件；若未设置则回退到全局默认。
  - 若启用线程更新且存在历史 threadTs 与 channelId，则切换到 chat.update 并携带 ts 与 channel。
  - 发送请求并解析响应：支持 JSON 与纯文本响应；记录 threadTs 与 channelId 以便后续更新。
- 错误处理：统一分类为客户端/服务端错误，结合 Retrier 判定重试。

```mermaid
flowchart TD
Start(["进入 Notify"]) --> Tmpl["渲染模板/提取分组键"]
Tmpl --> BuildReq["构造请求体(文本+附件+字段+动作)"]
BuildReq --> DecideURL{"选择 API URL"}
DecideURL --> |App Token| UseApp["注入 Authorization<br/>使用 App URL"]
DecideURL --> |Webhook| UseHook["使用 Webhook URL"]
UseApp --> Send["发送请求"]
UseHook --> Send
Send --> Resp{"响应类型"}
Resp --> |JSON| ParseJSON["解析 JSON 响应"]
Resp --> |纯文本| ParseText["检查响应内容"]
ParseJSON --> OK{"ok 为真?"}
ParseText --> OK
OK --> |是| Save["保存 threadTs/channelId(如可用)"]
OK --> |否| Err["返回错误(客户端/服务端)"]
Save --> End(["完成"])
Err --> End
```

**图表来源**
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)
- [notify/slack/slack.go:271-295](file://notify/slack/slack.go#L271-L295)

**章节来源**
- [notify/slack/slack.go:104-269](file://notify/slack/slack.go#L104-L269)
- [notify/slack/slack.go:271-295](file://notify/slack/slack.go#L271-L295)

### 配置模型与合并策略
- SlackConfig 字段涵盖：频道、用户名、图标、链接名称、消息文本、标题、预文本、正文、回退、回调 ID、图片/缩略图、页脚、颜色、Markdown 渲染范围、字段列表、动作列表、API URL、API URL 文件、App URL、App Token、App Token 文件、HTTP 配置、超时、是否更新消息等。
- 全局配置合并：
  - 若未显式设置 App Token 或其文件，且未设置 HTTP 授权或 API URL，则从全局复制 App Token 与 App Token 文件。
  - 若设置了 App Token 或其文件，则自动注入 Authorization(Bearer) 并将 API URL 设为 App URL。
  - 若未设置 API URL 与 API URL 文件，则从全局复制。
  - 当同时设置 App Token 与 API URL 时，要求两者指向同一目标以兼容旧方案。
- 校验规则：
  - 同一来源仅允许二选一（App Token 与 App Token 文件；API URL 与 API URL 文件）。
  - 必须至少设置 App Token/App Token 文件 或 API URL/API URL 文件之一。
  - 使用 App Token 时禁止同时设置 HTTP 授权头。

```mermaid
classDiagram
class SlackConfig {
+string Channel
+string Username
+string IconEmoji
+string IconURL
+bool LinkNames
+string MessageText
+string Title
+string Pretext
+string Text
+string Fallback
+string CallbackID
+string ImageURL
+string ThumbURL
+string Footer
+string Color
+string[] MrkdwnIn
+SlackField[] Fields
+SlackAction[] Actions
+SecretURL APIURL
+string APIURLFile
+URL AppURL
+Secret AppToken
+string AppTokenFile
+HTTPClientConfig HTTPConfig
+Duration Timeout
+bool UpdateMessage
}
class GlobalConfig {
+SecretURL SlackAPIURL
+string SlackAPIURLFile
+Secret SlackAppToken
+string SlackAppTokenFile
+URL SlackAppURL
}
SlackConfig --> GlobalConfig : "合并/回退"
```

**图表来源**
- [config/notifiers.go:523-620](file://config/notifiers.go#L523-L620)
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/config.go:814-818](file://config/config.go#L814-L818)

**章节来源**
- [config/notifiers.go:523-620](file://config/notifiers.go#L523-L620)
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/config.go:814-818](file://config/config.go#L814-L818)

### 接收器构建与集成
- 接收器配置中包含多个 SlackConfigs，每个都会被实例化为独立的通知器。
- 构建时传入模板、日志与 HTTP 客户端选项，最终包装为 Integration。

**章节来源**
- [config/receiver/receiver.go:81-83](file://config/receiver/receiver.go#L81-L83)

### 富文本、附件与交互式组件
- 富文本：通过 mrkdwn_in 控制 Markdown 渲染范围，默认对 fallback、pretext、text 生效。
- 附件：支持 title、title_link、pretext、text、fallback、callback_id、fields、actions、image_url、thumb_url、footer、color、mrkdwn_in。
- 字段（fields）：每条字段需提供 title 与 value；可选 short 控制布局；未显式设置时继承全局 short_fields。
- 动作（actions）：支持 type、text、url、style、name、value；可选 confirm_field（title、text、ok_text、dismiss_text）。
- 交互式组件：Slack 侧支持按钮、菜单等，具体样式与行为由 actions 与 confirm_field 驱动。

**章节来源**
- [notify/slack/slack.go:120-191](file://notify/slack/slack.go#L120-L191)
- [notify/slack/slack.go:79-94](file://notify/slack/slack.go#L79-L94)

### 线程消息更新与通知日志
- 当启用 update_message 且存在历史 threadTs 与 channelId 时，将使用 chat.update 更新已有消息。
- 成功响应后，若返回 ts 与 channel，会写入通知日志，供后续更新使用。
- 若未启用 update_message 或未找到历史信息，则按常规 chat.postMessage 发送新消息。

```mermaid
sequenceDiagram
participant N as "Slack Notifier"
participant S as "NFLOG Store"
participant A as "Slack API"
N->>S : 读取 threadTs/channelId
alt 找到历史
N->>A : chat.update(ts, channel, payload)
else 未找到历史
N->>A : chat.postMessage(payload)
end
A-->>N : 响应(含 ts/channel)
N->>S : 写入 threadTs/channelId
```

**图表来源**
- [notify/slack/slack.go:220-240](file://notify/slack/slack.go#L220-L240)
- [notify/slack/slack.go:288-293](file://notify/slack/slack.go#L288-L293)

**章节来源**
- [notify/slack/slack.go:220-240](file://notify/slack/slack.go#L220-L240)
- [notify/slack/slack.go:288-293](file://notify/slack/slack.go#L288-L293)

### API 使用方法
- chat.postMessage：用于首次发送消息；payload 包含 channel、username、icon_*、link_names、text、attachments 等。
- chat.update：用于更新已发送消息；需要 channel 与 ts；payload 可包含 text 与 attachments。
- Incoming Webhook：当使用 Webhook URL 时，直接向 Webhook URL 发送 POST 请求，响应为纯文本“ok”表示成功。

**章节来源**
- [notify/slack/slack.go:193-202](file://notify/slack/slack.go#L193-L202)
- [notify/slack/slack.go:234-237](file://notify/slack/slack.go#L234-L237)
- [notify/slack/slack.go:297-306](file://notify/slack/slack.go#L297-L306)

### 消息模板配置示例
以下示例来自测试数据文件，展示了不同配置组合与场景：
- 使用全局 App Token 与多接收器配置
- 同时设置 App Token 与 App Token 文件（冲突）
- 同时设置 API URL 与 API URL 文件（冲突）
- 同时设置 App Token 与 API URL（兼容旧方案）
- 使用 API URL 文件与覆盖文件
- 未设置 API URL 或 Token（报错）
- 使用 Webhook URL 与 update_message（不建议）

**章节来源**
- [config/testdata/conf.slack-default-app-token.yml:1-30](file://config/testdata/conf.slack-default-app-token.yml#L1-L30)
- [config/testdata/conf.slack-both-file-and-token.yml:1-12](file://config/testdata/conf.slack-both-file-and-token.yml#L1-L12)
- [config/testdata/conf.slack-both-file-and-url.yml:1-12](file://config/testdata/conf.slack-both-file-and-url.yml#L1-L12)
- [config/testdata/conf.slack-both-url-and-token.yml:1-12](file://config/testdata/conf.slack-both-url-and-token.yml#L1-L12)
- [config/testdata/conf.slack-default-api-url-file.yml:1-20](file://config/testdata/conf.slack-default-api-url-file.yml#L1-L20)
- [config/testdata/conf.slack-no-api-url-or-token.yml:1-9](file://config/testdata/conf.slack-no-api-url-or-token.yml#L1-L9)
- [config/testdata/conf.slack-update-message-and-webhook.yml:1-14](file://config/testdata/conf.slack-update-message-and-webhook.yml#L1-L14)

## 依赖分析
- Notifier 依赖：
  - 模板引擎：用于渲染标题、正文、字段、动作等。
  - HTTP 客户端：发送请求并支持超时控制。
  - Retrier：根据状态码判断是否重试。
  - 通知日志：存储 threadTs 与 channelId 以支持线程更新。
- 配置依赖：
  - 全局配置与接收器配置合并，确保 App Token 与 API URL 的一致性与合法性。
  - 接收器构建器将 SlackConfigs 实例化为通知器。

```mermaid
graph LR
Tmpl["模板引擎"] --> Notifier["Slack Notifier"]
HTTP["HTTP 客户端"] --> Notifier
Retrier["Retrier"] --> Notifier
NFLOG["通知日志"] --> Notifier
Global["全局配置"] --> Merge["配置合并/校验"]
Merge --> Receiver["接收器配置"]
Receiver --> Builder["接收器构建器"]
Builder --> Notifier
```

**图表来源**
- [notify/slack/slack.go:51-64](file://notify/slack/slack.go#L51-L64)
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/receiver/receiver.go:81-83](file://config/receiver/receiver.go#L81-L83)

**章节来源**
- [notify/slack/slack.go:51-64](file://notify/slack/slack.go#L51-L64)
- [config/config.go:395-431](file://config/config.go#L395-L431)
- [config/receiver/receiver.go:81-83](file://config/receiver/receiver.go#L81-L83)

## 性能考虑
- 超时控制：可通过配置项设置请求超时，避免长时间阻塞。
- 重试策略：基于状态码进行分类，服务端错误（5xx）通常可重试，客户端错误（4xx）一般不可重试。
- 线程更新：复用历史 ts 与 channel，减少重复发送，提升用户体验。
- 模板渲染：尽量避免复杂模板，减少渲染开销。

**章节来源**
- [notify/slack/slack.go:204-208](file://notify/slack/slack.go#L204-L208)
- [notify/slack/slack_test.go:243-294](file://notify/slack/slack_test.go#L243-L294)

## 故障排查指南
常见问题与定位要点：
- URL 与令牌冲突：同时设置 App Token 与 App Token 文件、API URL 与 API URL 文件会触发校验错误。
- App Token 与 HTTP 授权冲突：使用 App Token 时禁止设置 HTTP 授权头。
- 缺少必要配置：未设置 App Token/App Token 文件或 API URL/API URL 文件会导致初始化失败。
- Webhook 与线程更新：Webhook URL 不支持 chat.update，因此 update_message 在此场景无效。
- 响应解析：
  - JSON 响应：需确保 JSON 结构正确，error 字段非空时视为客户端错误。
  - 纯文本响应：仅当内容为“ok”时视为成功。
- 超时与泄漏：确保上下文超时生效，避免请求挂起；错误时进行响应体清理。

```mermaid
flowchart TD
Cfg["配置校验"] --> |冲突| ErrCfg["报错: 冲突配置"]
Cfg --> |合法| Build["构建通知器"]
Build --> Send["发送请求"]
Send --> Resp{"响应类型"}
Resp --> |JSON| CheckJSON["检查 ok/error"]
Resp --> |纯文本| CheckText["检查内容是否为 ok"]
CheckJSON --> |ok=false| ClientErr["客户端错误"]
CheckText --> |非 ok| ClientErr
ClientErr --> Retry{"是否可重试?"}
Retry --> |是| Backoff["指数退避重试"]
Retry --> |否| Fail["失败并记录原因"]
```

**图表来源**
- [config/config.go:300-315](file://config/config.go#L300-L315)
- [config/config.go:420-430](file://config/config.go#L420-L430)
- [notify/slack/slack.go:271-295](file://notify/slack/slack.go#L271-L295)
- [notify/slack/slack_test.go:120-241](file://notify/slack/slack_test.go#L120-L241)

**章节来源**
- [config/config.go:300-315](file://config/config.go#L300-L315)
- [config/config.go:420-430](file://config/config.go#L420-L430)
- [notify/slack/slack.go:271-295](file://notify/slack/slack.go#L271-L295)
- [notify/slack/slack_test.go:120-241](file://notify/slack/slack_test.go#L120-L241)

## 结论
Alertmanager 的 Slack 集成提供了灵活的配置与强大的扩展能力：既支持 App Token 的标准 API 调用，也兼容 Incoming Webhook；通过字段与动作实现丰富的富文本与交互体验；借助通知日志实现线程消息的持续更新。遵循配置校验与错误分类机制，可在生产环境中稳定运行并具备良好的可观测性与可维护性。

## 附录

### Slack 通知配置清单（摘要）
- 认证与权限
  - App Token：推荐使用；自动注入 Authorization 头并使用 App URL。
  - Webhook URL：适用于简单场景；不支持 chat.update。
- API URL 与文件
  - 支持 inline URL 与文件两种形式；二者互斥。
- 消息内容
  - 文本：message_text（顶层文本）与 text（附件文本）。
  - 标题、预文本、正文、回退、回调 ID、图片/缩略图、页脚、颜色。
  - Markdown 渲染范围：mrkdwn_in。
- 字段与动作
  - 字段：title、value、short（可选）。
  - 动作：type、text、url、style、name、value；可选 confirm_field。
- 线程更新
  - update_message：启用后复用历史 threadTs 与 channelId。
- 超时与重试
  - timeout：请求超时。
  - Retrier：基于状态码的重试策略。

**章节来源**
- [notify/slack/slack.go:67-94](file://notify/slack/slack.go#L67-L94)
- [notify/slack/slack.go:120-191](file://notify/slack/slack.go#L120-L191)
- [config/config.go:395-431](file://config/config.go#L395-L431)