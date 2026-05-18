# RocketChat 集成

<cite>
**本文引用的文件**
- [notify/rocketchat/rocketchat.go](file://notify/rocketchat/rocketchat.go)
- [config/notifiers.go](file://config/notifiers.go)
- [config/receiver/receiver.go](file://config/receiver/receiver.go)
- [config/testdata/conf.rocketchat-default-token.yml](file://config/testdata/conf.rocketchat-default-token.yml)
- [config/testdata/conf.rocketchat-default-token-file.yml](file://config/testdata/conf.rocketchat-default-token-file.yml)
- [config/testdata/conf.rocketchat-both-token-and-tokenfile.yml](file://config/testdata/conf.rocketchat-both-token-and-tokenfile.yml)
- [config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml](file://config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml)
- [config/testdata/conf.rocketchat-no-token.yml](file://config/testdata/conf.rocketchat-no-token.yml)
- [notify/rocketchat/rocketchat_test.go](file://notify/rocketchat/rocketchat_test.go)
- [docs/integrations.md](file://docs/integrations.md)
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
本文件面向需要在 Alertmanager 中集成 Rocket.Chat 的工程团队，系统性说明 Rocket.Chat 通知器的配置与使用方式，包括认证（个人访问令牌）、消息体结构与格式化、频道选择、按钮动作、错误处理与重试策略，并提供可直接参考的配置示例与最佳实践。

## 项目结构
Rocket.Chat 集成位于通知器子模块中，核心实现与配置定义如下：
- 通知器实现：notify/rocketchat/rocketchat.go
- 配置结构与校验：config/notifiers.go
- 接收器构建入口：config/receiver/receiver.go
- 配置样例与测试：config/testdata/*.yml
- 文档索引：docs/integrations.md

```mermaid
graph TB
subgraph "配置层"
CFG["config/notifiers.go<br/>定义 Rocket.Chat 配置结构与校验"]
RX["config/receiver/receiver.go<br/>接收器构建入口"]
TDATA["config/testdata/*.yml<br/>配置示例与边界用例"]
end
subgraph "通知层"
RC_IMPL["notify/rocketchat/rocketchat.go<br/>通知器实现与发送流程"]
end
CFG --> RC_IMPL
RX --> RC_IMPL
TDATA --> CFG
TDATA --> RX
```

图表来源
- [config/notifiers.go:1120-1163](file://config/notifiers.go#L1120-L1163)
- [config/receiver/receiver.go:114-116](file://config/receiver/receiver.go#L114-L116)
- [notify/rocketchat/rocketchat.go:89-115](file://notify/rocketchat/rocketchat.go#L89-L115)

章节来源
- [config/notifiers.go:1120-1163](file://config/notifiers.go#L1120-L1163)
- [config/receiver/receiver.go:114-116](file://config/receiver/receiver.go#L114-L116)
- [notify/rocketchat/rocketchat.go:89-115](file://notify/rocketchat/rocketchat.go#L89-L115)

## 核心组件
- 通知器 Notifier：负责从模板渲染消息、构造 Rocket.Chat REST 请求体、设置认证头、调用 API 并处理响应。
- 配置结构 RocketchatConfig：定义认证令牌、API 地址、频道、消息标题/正文、附件字段、按钮动作等。
- 接收器构建：BuildReceiverIntegrations 将接收器中的 rocketchat_configs 实例化为通知器。

关键职责与行为
- 认证：通过 X-Auth-Token 和 X-User-Id 头部传递个人访问令牌与用户 ID。
- 消息体：采用 chat.postMessage 的 REST API，支持标题、正文、颜色、图片、缩略图、字段与按钮动作。
- 错误处理：对非 2xx 响应进行分类；同时解析 JSON 成功标志与错误信息，区分可重试与不可重试。

章节来源
- [notify/rocketchat/rocketchat.go:37-47](file://notify/rocketchat/rocketchat.go#L37-L47)
- [notify/rocketchat/rocketchat.go:52-75](file://notify/rocketchat/rocketchat.go#L52-L75)
- [notify/rocketchat/rocketchat.go:83-87](file://notify/rocketchat/rocketchat.go#L83-L87)
- [notify/rocketchat/rocketchat.go:139-244](file://notify/rocketchat/rocketchat.go#L139-L244)
- [config/notifiers.go:1120-1147](file://config/notifiers.go#L1120-L1147)

## 架构总览
下图展示从接收器到 Rocket.Chat API 的调用链路与数据流。

```mermaid
sequenceDiagram
participant Rcv as "接收器"
participant Ntf as "通知器 Notifier"
participant RT as "认证传输适配器"
participant API as "Rocket.Chat REST API"
Rcv->>Ntf : "Notify(ctx, alerts)"
Ntf->>Ntf : "渲染模板/截断标题"
Ntf->>Ntf : "构造 PostMessage 与 Attachment"
Ntf->>RT : "设置 X-Auth-Token/X-User-Id"
RT->>API : "POST /api/v1/chat.postMessage"
API-->>RT : "响应(可能 200 但 success=false)"
RT-->>Ntf : "响应状态码与Body"
Ntf->>Ntf : "Retrier 判定/检查 JSON success"
Ntf-->>Rcv : "返回是否重试与错误原因"
```

图表来源
- [notify/rocketchat/rocketchat.go:139-244](file://notify/rocketchat/rocketchat.go#L139-L244)
- [notify/rocketchat/rocketchat.go:83-87](file://notify/rocketchat/rocketchat.go#L83-L87)

## 详细组件分析

### 认证与初始化
- 支持两种令牌来源：内联密文与文件路径。同一令牌仅允许二选一。
- 初始化时读取 Token 与 TokenID，分别用于 X-Auth-Token 与 X-User-Id。
- 使用自定义 RoundTripper 在每次请求中注入认证头。

```mermaid
flowchart TD
Start(["初始化"]) --> CheckToken["读取 Token 或 TokenFile"]
CheckToken --> TokenOK{"成功？"}
TokenOK -- 否 --> ErrToken["报错：令牌来源冲突或缺失"]
TokenOK -- 是 --> CheckTokenID["读取 TokenID 或 TokenIDFile"]
CheckTokenID --> TokenIDOK{"成功？"}
TokenIDOK -- 否 --> ErrTokenID["报错：令牌来源冲突或缺失"]
TokenIDOK -- 是 --> WrapRT["包装 Transport 注入认证头"]
WrapRT --> Done(["完成"])
```

图表来源
- [notify/rocketchat/rocketchat.go:90-115](file://notify/rocketchat/rocketchat.go#L90-L115)
- [notify/rocketchat/rocketchat.go:117-137](file://notify/rocketchat/rocketchat.go#L117-L137)
- [config/notifiers.go:1149-1163](file://config/notifiers.go#L1149-L1163)

章节来源
- [notify/rocketchat/rocketchat.go:90-115](file://notify/rocketchat/rocketchat.go#L90-L115)
- [notify/rocketchat/rocketchat.go:117-137](file://notify/rocketchat/rocketchat.go#L117-L137)
- [config/notifiers.go:1149-1163](file://config/notifiers.go#L1149-L1163)

### 消息体与格式化
- 消息体结构：包含频道、别名、头像、表情、附件数组。
- 附件支持：标题、标题链接、文本、图片、缩略图、颜色、字段列表、按钮动作。
- 字段短列：可通过全局 short_fields 或单个字段的 short 控制布局。
- 按钮动作：当前仅支持按钮类型，支持显示文本、跳转 URL 与触发消息。

```mermaid
classDiagram
class PostMessage {
+string Channel
+string Text
+bool ParseUrls
+string Alias
+string Emoji
+string Avatar
+Attachment[] Attachments
+AttachmentAction[] Actions
}
class Attachment {
+string Title
+string TitleLink
+string Text
+string ImageURL
+string ThumbURL
+string Color
+AttachmentField[] Fields
+AttachmentAction[] Actions
}
class AttachmentField {
+string Title
+string Value
+bool Short
}
class AttachmentAction {
+string Type
+string Text
+string URL
+string Msg
}
PostMessage --> Attachment : "包含"
Attachment --> AttachmentField : "包含"
Attachment --> AttachmentAction : "包含"
```

图表来源
- [notify/rocketchat/rocketchat.go:52-75](file://notify/rocketchat/rocketchat.go#L52-L75)
- [notify/rocketchat/rocketchat.go:164-205](file://notify/rocketchat/rocketchat.go#L164-L205)

章节来源
- [notify/rocketchat/rocketchat.go:52-75](file://notify/rocketchat/rocketchat.go#L52-L75)
- [notify/rocketchat/rocketchat.go:164-205](file://notify/rocketchat/rocketchat.go#L164-L205)

### 发送流程与错误处理
- 渲染模板：标题、正文、字段、动作文本均支持模板渲染。
- 截断标题：超过最大字符长度会被截断并记录告警日志。
- 发送请求：构造 JSON 并向 APIURL.JoinPath("api/v1/chat.postMessage") 发送。
- 错误处理：
  - 非 2xx：交由 Retrier 判定是否重试。
  - 即使 200 也可能返回 success=false：解析 JSON，若失败则返回客户端错误原因。

```mermaid
flowchart TD
Enter(["Notify 入口"]) --> Render["渲染模板/截断标题"]
Render --> Build["构造 PostMessage/Attachment"]
Build --> Encode["序列化 JSON"]
Encode --> Send["POST /api/v1/chat.postMessage"]
Send --> Resp{"响应状态码"}
Resp --> |非 2xx| Retry["Retrier 判定重试"]
Resp --> |2xx| Parse["解析 JSON success"]
Parse --> Success{"success=true？"}
Success -- 否 --> ClientErr["返回客户端错误原因"]
Success -- 是 --> Done["发送成功"]
Retry --> Done
```

图表来源
- [notify/rocketchat/rocketchat.go:139-244](file://notify/rocketchat/rocketchat.go#L139-L244)
- [notify/rocketchat/rocketchat.go:246-272](file://notify/rocketchat/rocketchat.go#L246-L272)

章节来源
- [notify/rocketchat/rocketchat.go:139-244](file://notify/rocketchat/rocketchat.go#L139-L244)
- [notify/rocketchat/rocketchat.go:246-272](file://notify/rocketchat/rocketchat.go#L246-L272)

### 配置项与示例
- 认证令牌与文件：token/token_file、token_id/token_id_file，二者互斥。
- API 地址：api_url，默认指向 Rocket.Chat REST API。
- 频道：channel，支持 #频道 或 @用户。
- 消息与附件：title/title_link/text/color/image_url/thumb_url/icon_url/emoji/link_names。
- 字段：fields[]，支持每个字段的 short 覆盖全局 short_fields。
- 动作：actions[]，当前仅支持按钮类型，支持 text、url、msg。

示例参考
- 全局令牌与覆盖令牌：[conf.rocketchat-default-token.yml](file://config/testdata/conf.rocketchat-default-token.yml)
- 全局令牌文件与覆盖令牌文件：[conf.rocketchat-default-token-file.yml](file://config/testdata/conf.rocketchat-default-token-file.yml)
- 冲突场景（令牌与令牌文件同时存在）：[conf.rocketchat-both-token-and-tokenfile.yml](file://config/testdata/conf.rocketchat-both-token-and-tokenfile.yml)
- 冲突场景（令牌ID与令牌ID文件同时存在）：[conf.rocketchat-both-tokenid-and-tokenidfile.yml](file://config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml)
- 缺失令牌：[conf.rocketchat-no-token.yml](file://config/testdata/conf.rocketchat-no-token.yml)

章节来源
- [config/notifiers.go:1120-1147](file://config/notifiers.go#L1120-L1147)
- [config/testdata/conf.rocketchat-default-token.yml:1-23](file://config/testdata/conf.rocketchat-default-token.yml#L1-L23)
- [config/testdata/conf.rocketchat-default-token-file.yml:1-23](file://config/testdata/conf.rocketchat-default-token-file.yml#L1-L23)
- [config/testdata/conf.rocketchat-both-token-and-tokenfile.yml:1-21](file://config/testdata/conf.rocketchat-both-token-and-tokenfile.yml#L1-L21)
- [config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml:1-21](file://config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml#L1-L21)
- [config/testdata/conf.rocketchat-no-token.yml:1-20](file://config/testdata/conf.rocketchat-no-token.yml#L1-L20)

### 集成入口与接收器构建
- 接收器构建函数会遍历接收器中的 rocketchat_configs，并实例化对应的通知器。
- 该机制确保配置文件中定义的每个 Rocket.Chat 接收器都能被正确启用。

章节来源
- [config/receiver/receiver.go:114-116](file://config/receiver/receiver.go#L114-L116)

## 依赖分析
- 通知器依赖配置结构与模板渲染能力，通过 HTTP 客户端发送请求。
- 认证通过自定义 RoundTripper 注入头部，避免在业务逻辑中重复处理。
- 错误处理与重试策略由 Retrier 统一管理，保证对外暴露一致的错误语义。

```mermaid
graph LR
Cfg["config/notifiers.go<br/>RocketchatConfig"] --> Impl["notify/rocketchat/rocketchat.go<br/>Notifier"]
Tmpl["模板系统"] --> Impl
Impl --> API["Rocket.Chat REST API"]
Impl --> Retry["Retrier"]
```

图表来源
- [config/notifiers.go:1120-1147](file://config/notifiers.go#L1120-L1147)
- [notify/rocketchat/rocketchat.go:89-115](file://notify/rocketchat/rocketchat.go#L89-L115)
- [notify/rocketchat/rocketchat.go:228-241](file://notify/rocketchat/rocketchat.go#L228-L241)

章节来源
- [config/notifiers.go:1120-1147](file://config/notifiers.go#L1120-L1147)
- [notify/rocketchat/rocketchat.go:89-115](file://notify/rocketchat/rocketchat.go#L89-L115)
- [notify/rocketchat/rocketchat.go:228-241](file://notify/rocketchat/rocketchat.go#L228-L241)

## 性能考虑
- 模板渲染与 JSON 序列化开销较小，主要瓶颈在外部 API 延迟与限流。
- 建议：
  - 合理分组告警，减少单次发送的消息体量。
  - 使用短字段布局（short_fields）提升移动端可读性。
  - 控制附件数量与图片大小，避免超长文本导致截断与额外网络消耗。

## 故障排查指南
常见问题与定位建议
- 令牌来源冲突：当同时配置 token 与 token_file，或 token_id 与 token_id_file 时会报错。请确认仅使用一种方式。
- 缺少令牌：未在全局或接收器配置中提供有效令牌时会报错。请检查配置文件与文件权限。
- API 返回 200 但失败：Rocket.Chat 可能返回 success=false 的 JSON。请查看错误原因并修正消息体。
- 频道不可达：确认 channel 名称正确（#频道 或 @用户），并确保机器人有相应权限。
- 重试策略：根据响应状态码与 Retrier 行为判断是否可重试。对于 4xx 类错误通常不可重试。

章节来源
- [config/testdata/conf.rocketchat-both-token-and-tokenfile.yml:1285-1293](file://config/testdata/conf.rocketchat-both-token-and-tokenfile.yml#L1285-L1293)
- [config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml:1295-1303](file://config/testdata/conf.rocketchat-both-tokenid-and-tokenidfile.yml#L1295-L1303)
- [config/testdata/conf.rocketchat-no-token.yml:1305-1313](file://config/testdata/conf.rocketchat-no-token.yml#L1305-L1313)
- [notify/rocketchat/rocketchat.go:228-241](file://notify/rocketchat/rocketchat.go#L228-L241)
- [notify/rocketchat/rocketchat_test.go:31-48](file://notify/rocketchat/rocketchat_test.go#L31-L48)

## 结论
Rocket.Chat 集成通过个人访问令牌认证，基于 chat.postMessage API 发送富文本消息。其配置灵活，支持字段与按钮动作，具备完善的错误处理与重试机制。建议在生产环境中优先使用令牌文件方式管理敏感信息，并结合分组策略与短字段布局优化消息呈现与性能。

## 附录

### 配置要点速查
- 认证：token/token_file 与 token_id/token_id_file 二选一。
- API：api_url 指向 Rocket.Chat REST API 根地址。
- 频道：channel 支持 #频道 或 @用户。
- 消息：title/title_link/text/color/emoji/icon_url/link_names。
- 附件：image_url/thumb_url/fields/actions。
- 字段：fields[].short 覆盖全局 short_fields。
- 动作：actions[].type=button，支持 text/url/msg。

章节来源
- [config/notifiers.go:1120-1147](file://config/notifiers.go#L1120-L1147)

### 相关文档索引
- 集成概览与 Rocket.Chat 参考：[docs/integrations.md](file://docs/integrations.md#L23)

章节来源
- [docs/integrations.md:23](file://docs/integrations.md#L23)