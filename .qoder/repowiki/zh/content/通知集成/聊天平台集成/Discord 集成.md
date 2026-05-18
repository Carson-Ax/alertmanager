# Discord 集成

<cite>
**本文引用的文件**
- [discord.go](file://notify/discord/discord.go)
- [discord_test.go](file://notify/discord/discord_test.go)
- [notifiers.go](file://config/notifiers.go)
- [default.tmpl](file://template/default.tmpl)
- [notify.go](file://notify/notify.go)
- [util.go](file://notify/util.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与限制](#性能与限制)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向在 Alertmanager 中集成 Discord 的用户与维护者，系统性说明如何配置 Discord Webhook、认证方式、消息发送流程、模板与富文本渲染、频道/角色提及能力边界、媒体与表情支持现状、Discord 特有 API 限制与速率限制、安全配置建议以及最佳实践与故障排查方法。文档严格基于仓库源码进行分析与总结，避免臆测。

## 项目结构
与 Discord 集成直接相关的代码分布在以下模块：
- 配置层：定义 Discord 接收器配置项与默认模板片段
- 通知层：实现 Discord Notifier，负责模板渲染、请求构造与发送
- 工具层：HTTP 客户端封装、重试策略、字符串截断等通用能力
- 模板层：提供默认的 Discord 模板片段（标题、内容、消息体）

```mermaid
graph TB
subgraph "配置层"
CFG["config/notifiers.go<br/>定义 DiscordConfig 与默认值"]
end
subgraph "通知层"
DISC["notify/discord/discord.go<br/>实现 Discord Notifier"]
UTIL["notify/util.go<br/>HTTP/重试/截断工具"]
end
subgraph "模板层"
TPL["template/default.tmpl<br/>默认 discord.* 模板片段"]
end
subgraph "注册与路由"
REG["notify/notify.go<br/>集成注册列表"]
end
CFG --> DISC
TPL --> DISC
UTIL --> DISC
REG --> DISC
```

**图表来源**
- [notifiers.go:56-63](file://config/notifiers.go#L56-L63)
- [discord.go:64-78](file://notify/discord/discord.go#L64-L78)
- [util.go:42-52](file://notify/util.go#L42-L52)
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)
- [notify.go:391-402](file://notify/notify.go#L391-L402)

**章节来源**
- [notifiers.go:56-63](file://config/notifiers.go#L56-L63)
- [discord.go:64-78](file://notify/discord/discord.go#L64-L78)
- [util.go:42-52](file://notify/util.go#L42-L52)
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)
- [notify.go:391-402](file://notify/notify.go#L391-L402)

## 核心组件
- DiscordConfig：接收器配置对象，包含 Webhook 地址或地址文件、HTTP 客户端配置、标题/消息/内容模板、用户名与头像等字段
- Notifier：实现 Discord 通知发送逻辑，负责模板渲染、长度截断、颜色选择、Webhook URL 解析与请求发送
- 模板片段：提供默认的 discord.default.title、discord.default.message、discord.default.content
- 工具函数：HTTP 客户端创建、JSON 发送、重试策略、字符串按“字符数”截断

**章节来源**
- [notifiers.go:270-296](file://config/notifiers.go#L270-L296)
- [discord.go:54-61](file://notify/discord/discord.go#L54-L61)
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)
- [util.go:103-115](file://notify/util.go#L103-L115)

## 架构总览
下图展示从接收器到 Discord Webhook 的调用链路与关键数据流：

```mermaid
sequenceDiagram
participant RC as "接收器"
participant NB as "通知管道"
participant DN as "Discord Notifier"
participant TM as "模板引擎"
participant HTTP as "HTTP 客户端"
participant DC as "Discord Webhook"
RC->>NB : "触发通知"
NB->>DN : "Notify(ctx, alerts)"
DN->>TM : "渲染标题/消息/内容模板"
TM-->>DN : "返回渲染结果"
DN->>DN : "按字符数截断标题/描述/正文"
DN->>DN : "根据状态设置颜色"
DN->>HTTP : "POST JSON 到 Webhook URL"
HTTP-->>DC : "发送请求"
DC-->>HTTP : "返回状态码"
HTTP-->>DN : "响应"
DN->>DN : "使用 Retrier 决定是否重试"
DN-->>NB : "返回是否需要重试"
NB-->>RC : "完成/重试"
```

**图表来源**
- [discord.go:94-185](file://notify/discord/discord.go#L94-L185)
- [util.go:69-94](file://notify/util.go#L69-L94)
- [util.go:229-259](file://notify/util.go#L229-L259)

**章节来源**
- [discord.go:94-185](file://notify/discord/discord.go#L94-L185)
- [util.go:69-94](file://notify/util.go#L69-L94)
- [util.go:229-259](file://notify/util.go#L229-L259)

## 详细组件分析

### Discord 配置与认证
- 配置项
  - webhook_url 或 webhook_url_file：二者二选一，且不可同时配置
  - http_config：用于配置代理、TLS、认证等 HTTP 客户端行为
  - title/message/content：模板键，分别控制 Embed 标题、描述与可选纯文本内容
  - username/ avatar_url：可选，用于设置机器人的显示名与头像
- 认证方式
  - Discord Webhook 使用 URL 作为认证载体；如需额外鉴权（如代理层），可通过 http_config.authorization 或其他代理/网关层实现
- URL 来源
  - 支持直接配置 URL 或从文件读取 URL（适合密钥管理）

**章节来源**
- [notifiers.go:270-296](file://config/notifiers.go#L270-L296)
- [discord.go:141-150](file://notify/discord/discord.go#L141-L150)

### 消息发送、编辑与删除
- 发送
  - Notifier 将模板渲染后的标题、描述、内容与颜色组合为 JSON，通过 HTTP POST 发送到 Discord Webhook
  - 若配置了 avatar_url，会进行基本的 URL 合法性校验
- 编辑与删除
  - 当前实现仅支持“发送”，不包含对已发送消息的“编辑/删除”操作
  - 如需编辑/删除，请在 Webhook 侧或上游服务中自行管理消息生命周期

**章节来源**
- [discord.go:152-185](file://notify/discord/discord.go#L152-L185)

### Embeds 格式与富文本
- Embeds 字段
  - 标题、描述、颜色三要素来自模板渲染与状态判断
  - 可选纯文本 content 字段，用于补充非 Embed 文本
- 富文本
  - 模板默认片段未启用 Markdown/富文本语法；若需富文本，可在自定义模板中使用 Markdown 并确保 Discord Webhook 允许
  - 注意 Discord 对 Embed 的长度限制（见“性能与限制”）

**章节来源**
- [discord.go:80-91](file://notify/discord/discord.go#L80-L91)
- [discord.go:110-131](file://notify/discord/discord.go#L110-L131)
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)

### 频道与角色提及
- 提及能力
  - 当前实现未提供对频道/角色的自动提及解析与注入
  - 若需提及，请在自定义模板中手动拼接 Discord 提及格式（例如 @角色、#频道）
- 建议
  - 在模板中使用变量与条件逻辑生成提及字符串，避免硬编码

**章节来源**
- [discord.go:152-168](file://notify/discord/discord.go#L152-L168)

### 媒体文件上传、表情与自定义表情
- 媒体上传
  - 当前实现未包含附件上传逻辑，无法直接发送图片/文件
- 表情与自定义表情
  - 模板与 Embed 不包含对表情/自定义表情的专用字段
  - 可在模板中直接拼接 Emoji 或使用 Discord 支持的 Unicode 表情

**章节来源**
- [discord.go:152-168](file://notify/discord/discord.go#L152-L168)

### 模板与默认片段
- 默认模板片段
  - discord.default.title：基于分组标签与告警状态生成标题
  - discord.default.message：列出“正在告警/已恢复”的告警明细
  - discord.default.content：默认为空，可用于补充纯文本内容
- 自定义模板
  - 可通过配置覆盖 title/message/content 模板键，以适配团队规范

**章节来源**
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)

### 错误处理与重试
- 重试策略
  - 2xx 成功，不重试
  - 5xx 与特定 4xx（可扩展）自动重试
  - 失败时返回带状态码与可选响应体详情的错误
- URL 泄露防护
  - 对 URL 类错误进行脱敏处理，避免日志泄露敏感信息

**章节来源**
- [util.go:229-259](file://notify/util.go#L229-L259)
- [util.go:54-62](file://notify/util.go#L54-L62)

## 依赖关系分析
- 注册与发现
  - “discord” 已纳入内置集成清单，确保接收器可被识别与实例化
- 组件耦合
  - Notifier 依赖模板、HTTP 客户端与重试器，职责清晰
  - 配置层与模板层通过键名解耦，便于扩展

```mermaid
graph LR
CFG["DiscordConfig<br/>config/notifiers.go"] --> NTF["Notifier<br/>notify/discord/discord.go"]
TPL["默认模板片段<br/>template/default.tmpl"] --> NTF
HTTP["HTTP 客户端<br/>notify/util.go"] --> NTF
RET["重试器<br/>notify/util.go"] --> NTF
REG["集成注册<br/>notify/notify.go"] --> NTF
```

**图表来源**
- [notifiers.go:56-63](file://config/notifiers.go#L56-L63)
- [discord.go:64-78](file://notify/discord/discord.go#L64-L78)
- [util.go:42-52](file://notify/util.go#L42-L52)
- [util.go:229-259](file://notify/util.go#L229-L259)
- [notify.go:391-402](file://notify/notify.go#L391-L402)

**章节来源**
- [notify.go:391-402](file://notify/notify.go#L391-L402)
- [discord.go:64-78](file://notify/discord/discord.go#L64-L78)

## 性能与限制
- 长度限制（Discord Embed 规范）
  - 标题最大字符数：256
  - 描述最大字符数：4096
  - 消息正文（content）最大字符数：2000
- 截断策略
  - 使用“按字符数截断”算法，超出部分以省略号结尾
- 颜色映射
  - 状态为“告警中”使用红色，状态为“已恢复”使用绿色，否则灰色
- 速率限制与 API 限制
  - 仓库未内置 Discord 速率限制处理逻辑；建议在 Webhook 侧或上游代理层实施限速与退避策略
  - 若出现 429/5xx，将按重试策略自动重试

**章节来源**
- [discord.go:38-51](file://notify/discord/discord.go#L38-L51)
- [discord.go:110-131](file://notify/discord/discord.go#L110-L131)
- [util.go:103-115](file://notify/util.go#L103-L115)

## 故障排查指南
- 常见问题定位
  - Webhook URL 配置错误：检查 webhook_url 与 webhook_url_file 是否互斥配置；确认 URL 正确且可访问
  - 模板渲染失败：检查模板键是否存在语法错误；查看日志中的模板错误信息
  - 颜色/内容异常：确认 alerts 状态与颜色映射；检查 content/title/message 的截断情况
  - URL 泄露：注意错误日志中 URL 已被脱敏
- 测试参考
  - 单元测试覆盖了重试、模板渲染、URL 文件读取与 URL 脱敏等场景，可作为本地验证的参考

**章节来源**
- [discord_test.go:43-58](file://notify/discord/discord_test.go#L43-L58)
- [discord_test.go:60-132](file://notify/discord/discord_test.go#L60-L132)
- [discord_test.go:134-150](file://notify/discord/discord_test.go#L134-L150)
- [discord_test.go:152-172](file://notify/discord/discord_test.go#L152-L172)
- [discord_test.go:174-231](file://notify/discord/discord_test.go#L174-L231)

## 结论
Alertmanager 的 Discord 集成以最小实现满足“发送 Embed 消息”的核心需求：通过 Webhook URL 发送 JSON 请求，结合模板与长度截断保障消息合规；未包含编辑/删除、附件上传、提及注入与表情专用字段。对于高并发与速率限制，建议在 Webhook 侧或代理层实施限速与退避策略，并结合重试机制提升稳定性。

## 附录

### 配置要点速查
- 必填项
  - webhook_url 或 webhook_url_file（二选一）
- 可选项
  - http_config（代理/TLS/认证）
  - title/message/content（模板键）
  - username/ avatar_url（机器人显示名与头像）
- 模板片段
  - discord.default.title
  - discord.default.message
  - discord.default.content

**章节来源**
- [notifiers.go:270-296](file://config/notifiers.go#L270-L296)
- [default.tmpl:127-138](file://template/default.tmpl#L127-L138)