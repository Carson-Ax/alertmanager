# Telegram 集成

<cite>
**本文引用的文件**
- [telegram.go](file://notify/telegram/telegram.go)
- [telegram_test.go](file://notify/telegram/telegram_test.go)
- [notifiers.go](file://config/notifiers.go)
- [configuration.md](file://docs/configuration.md)
- [integrations.md](file://docs/integrations.md)
- [conf.telegram-default-bot-token.yml](file://config/testdata/conf.telegram-default-bot-token.yml)
- [conf.telegram-default-bot-token-file.yml](file://config/testdata/conf.telegram-default-bot-token-file.yml)
- [conf.telegram-both-bot-token-and-file.yml](file://config/testdata/conf.telegram-both-bot-token-and-file.yml)
- [conf.telegram-no-bot-token.yml](file://config/testdata/conf.telegram-no-bot-token.yml)
- [notifiers_test.go](file://config/notifiers_test.go)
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
本文件面向在 Alertmanager 中集成 Telegram 的用户与运维人员，系统性说明如何通过 Bot Token 获取与配置、消息发送与格式化（Markdown/HTML）、频道与群组通知、媒体与键盘扩展能力，以及错误处理、API 限制与安全配置建议。内容基于仓库中 Telegram 通知器的实现与配置文档进行整理，确保可操作与可验证。

## 项目结构
Telegram 集成位于通知器子模块中，核心代码与配置项如下：
- 通知器实现：notify/telegram/telegram.go
- 配置结构体：config/notifiers.go 中的 TelegramConfig
- 文档与示例：docs/configuration.md、docs/integrations.md
- 测试数据与用法示例：config/testdata/*.yml
- 单元测试：notify/telegram/telegram_test.go

```mermaid
graph TB
subgraph "配置层"
CFG["TelegramConfig<br/>配置结构体"]
DOC["配置文档<br/>configuration.md"]
EX["示例配置<br/>testdata/*.yml"]
end
subgraph "通知器实现"
NTF["Notifier<br/>Notify/构造/客户端初始化"]
TPL["模板渲染<br/>notify.TmplText/TmplHTML"]
end
subgraph "外部服务"
BOT["Telegram Bot API"]
end
CFG --> NTF
DOC --> CFG
EX --> CFG
NTF --> TPL
NTF --> BOT
```

图表来源
- [telegram.go:37-167](file://notify/telegram/telegram.go#L37-L167)
- [notifiers.go:927-941](file://config/notifiers.go#L927-L941)
- [configuration.md:1769-1807](file://docs/configuration.md#L1769-L1807)

章节来源
- [telegram.go:1-168](file://notify/telegram/telegram.go#L1-L168)
- [notifiers.go:927-941](file://config/notifiers.go#L927-L941)
- [configuration.md:1769-1807](file://docs/configuration.md#L1769-L1807)

## 核心组件
- Notifier 结构体：封装配置、模板、日志、底层 Telegram 客户端与重试器。
- 构造函数 New：根据配置创建 HTTP 客户端与 Telegram Bot 客户端；设置离线模式与解析模式。
- 发送流程 Notify：提取分组键、渲染模板、按解析模式生成文本、读取 Bot Token 与 Chat ID、调用 sendMessage 发送消息。
- 辅助方法：getBotToken、getChatID 支持从配置或文件读取；createTelegramClient 创建底层客户端。

章节来源
- [telegram.go:37-65](file://notify/telegram/telegram.go#L37-L65)
- [telegram.go:67-127](file://notify/telegram/telegram.go#L67-L127)
- [telegram.go:129-167](file://notify/telegram/telegram.go#L129-L167)

## 架构总览
下图展示 Alertmanager 到 Telegram Bot API 的调用链路与关键参数传递。

```mermaid
sequenceDiagram
participant AM as "Alertmanager"
participant N as "Notifier"
participant T as "模板引擎"
participant C as "Telegram 客户端"
participant API as "Telegram Bot API"
AM->>N : "Notify(ctx, alerts...)"
N->>N : "提取分组键/准备上下文"
N->>T : "渲染模板(默认/HTML)"
T-->>N : "生成消息文本"
N->>N : "读取Bot Token/Chat ID"
N->>C : "Send(ChatID, Text, Options)"
C->>API : "POST /bot<TOKEN>/sendMessage"
API-->>C : "返回结果"
C-->>N : "消息ID/错误"
N-->>AM : "是否重试/错误"
```

图表来源
- [telegram.go:67-127](file://notify/telegram/telegram.go#L67-L127)
- [telegram.go:129-167](file://notify/telegram/telegram.go#L129-L167)

## 详细组件分析

### 组件一：配置结构体 TelegramConfig
- 字段说明（节选）：
  - http_config：HTTP 客户端配置
  - api_url：Telegram API 地址，默认 https://api.telegram.org
  - bot_token / bot_token_file：二选一，Bot Token 或其文件路径
  - chat_id / chat_id_file：二选一，目标聊天 ID 或其文件路径
  - message_thread_id：可选的消息主题线程 ID（用于话题）
  - message：消息模板
  - disable_notifications：是否静默推送
  - parse_mode：解析模式，支持 MarkdownV2、Markdown、HTML 或空字符串（纯文本）

- 关键约束与校验：
  - bot_token 与 bot_token_file 互斥
  - chat_id 与 chat_id_file 互斥
  - parse_mode 必须为受支持值之一
  - 至少需要一个 chat_id 或 chat_id_file

章节来源
- [notifiers.go:927-941](file://config/notifiers.go#L927-L941)
- [configuration.md:1769-1807](file://docs/configuration.md#L1769-L1807)
- [notifiers_test.go:1088-1156](file://config/notifiers_test.go#L1088-L1156)

### 组件二：通知器 Notifier
- 初始化：
  - 基于配置创建 HTTP 客户端
  - 使用 api_url、parse_mode 与 HTTP 客户端创建 Telegram Bot 客户端
  - 设置 Offline 模式以避免轮询
- 发送流程：
  - 渲染模板文本（默认或 HTML 模式）
  - 对 HTML 模式进行字符转义；对默认模式进行长度截断
  - 读取 Bot Token 与 Chat ID（优先文件）
  - 调用 sendMessage，传入禁用通知、禁用网页预览、消息主题线程等选项
- 错误处理：
  - 返回是否“需要重试”与具体错误
  - 内部使用 Retrier 进行状态码判定

```mermaid
classDiagram
class Notifier {
-conf : TelegramConfig
-tmpl : Template
-logger : slog.Logger
-client : telebot.Bot
-retrier : Retrier
+New(conf, tmpl, logger, httpOpts...) Notifier
+Notify(ctx, alerts...) (bool, error)
}
class TelegramConfig {
+HTTPConfig
+APIUrl
+BotToken
+BotTokenFile
+ChatID
+ChatIDFile
+MessageThreadID
+Message
+DisableNotifications
+ParseMode
}
Notifier --> TelegramConfig : "使用"
```

图表来源
- [telegram.go:37-65](file://notify/telegram/telegram.go#L37-L65)
- [telegram.go:67-127](file://notify/telegram/telegram.go#L67-L127)
- [notifiers.go:927-941](file://config/notifiers.go#L927-L941)

章节来源
- [telegram.go:37-127](file://notify/telegram/telegram.go#L37-L127)

### 组件三：消息格式化与长度控制
- 默认模式：
  - 使用模板渲染后，按最大字符数进行截断
  - 若发生截断，记录警告日志
- HTML 模式：
  - 使用 HTML 渲染模板
  - 当消息超过上限时，替换为提示文本，避免发送失败
- 字符上限：
  - 最大字符数常量为 4096（按 Unicode 码点计数）

```mermaid
flowchart TD
Start(["开始"]) --> Mode{"解析模式"}
Mode --> |默认| Trunc["按4096字符截断"]
Mode --> |HTML| LenCheck{"是否超限?"}
LenCheck --> |是| Fallback["使用提示文本"]
LenCheck --> |否| UseHTML["使用HTML文本"]
Trunc --> End(["结束"])
Fallback --> End
UseHTML --> End
```

图表来源
- [telegram.go:84-103](file://notify/telegram/telegram.go#L84-L103)

章节来源
- [telegram.go:84-103](file://notify/telegram/telegram.go#L84-L103)
- [telegram_test.go:142-171](file://notify/telegram/telegram_test.go#L142-L171)

### 组件四：Bot Token 与 Chat ID 的获取
- Bot Token：
  - 若配置了 bot_token_file，则从文件读取并去除空白字符
  - 否则使用配置中的 bot_token
- Chat ID：
  - 若配置了 chat_id_file，则从文件读取并解析为整数
  - 否则使用配置中的 chat_ID

章节来源
- [telegram.go:143-167](file://notify/telegram/telegram.go#L143-L167)

### 组件五：发送选项与行为
- 选项：
  - 禁用推送通知（静音）
  - 禁用网页预览
  - 指定消息主题线程（话题）
  - 解析模式（parse_mode）
- 行为：
  - 成功发送后记录消息 ID 与聊天 ID
  - 返回是否需要重试

章节来源
- [telegram.go:115-126](file://notify/telegram/telegram.go#L115-L126)

### 组件六：配置示例与校验
- 全局默认 Bot Token 与文件：
  - 示例配置展示了全局字段与接收器覆盖
- 互斥校验：
  - bot_token 与 bot_token_file 不能同时出现
  - chat_id 与 chat_id_file 不能同时出现
  - parse_mode 必须为受支持值
  - 缺少 chat_id 或 chat_id_file 将报错

章节来源
- [conf.telegram-default-bot-token.yml:1-14](file://config/testdata/conf.telegram-default-bot-token.yml#L1-L14)
- [conf.telegram-default-bot-token-file.yml:1-14](file://config/testdata/conf.telegram-default-bot-token-file.yml#L1-L14)
- [conf.telegram-both-bot-token-and-file.yml:1-15](file://config/testdata/conf.telegram-both-bot-token-and-file.yml#L1-L15)
- [conf.telegram-no-bot-token.yml:1-8](file://config/testdata/conf.telegram-no-bot-token.yml#L1-L8)
- [notifiers_test.go:1088-1156](file://config/notifiers_test.go#L1088-L1156)

## 依赖关系分析
- 外部库：telebot.v3（Telegram Bot 客户端）
- 内部模块：notify（重试器、模板工具）、template（模板渲染）、config（配置结构体）
- 关键依赖链：配置 → 通知器 → 模板 → Telegram 客户端 → Telegram API

```mermaid
graph LR
CFG["TelegramConfig"] --> NTF["Notifier"]
NTF --> TPL["Template 工具"]
NTF --> CL["telebot.Bot"]
CL --> API["Telegram Bot API"]
```

图表来源
- [telegram.go:16-32](file://notify/telegram/telegram.go#L16-L32)
- [telegram.go:47-64](file://notify/telegram/telegram.go#L47-L64)

章节来源
- [telegram.go:16-32](file://notify/telegram/telegram.go#L16-L32)
- [telegram.go:47-64](file://notify/telegram/telegram.go#L47-L64)

## 性能与限制
- 消息长度限制：默认与 HTML 模式均受 4096 字符上限约束；超过时默认模式截断，HTML 模式替换为提示文本。
- 并发与重试：内部使用 Retrier 对常见状态码进行判定，决定是否重试。
- 网络与解析：使用自定义 HTTP 客户端，可结合全局 http_config 控制超时、代理等。
- 离线模式：Telegram 客户端设置为 Offline，避免不必要的轮询开销。

章节来源
- [telegram.go:34](file://notify/telegram/telegram.go#L34)
- [telegram.go:84-103](file://notify/telegram/telegram.go#L84-L103)
- [telegram_test.go:67-89](file://notify/telegram/telegram_test.go#L67-L89)

## 故障排查指南
- 常见错误类型与定位：
  - 配置互斥冲突：检查 bot_token 与 bot_token_file、chat_id 与 chat_id_file 是否同时设置
  - 未知解析模式：确认 parse_mode 仅使用受支持值
  - 缺少 chat_id：确保至少配置 chat_id 或 chat_id_file
  - 文件读取失败：确认 bot_token_file 与 chat_id_file 路径存在且可读
  - 消息过长：默认模式会截断，HTML 模式会替换为提示文本
- 日志与调试：
  - 成功发送后记录 message_id 与 chat_id，便于核对
  - 截断场景会输出警告日志
- 重试策略：
  - 使用内置 Retrier 对状态码进行判定，必要时自动重试

章节来源
- [notifiers_test.go:1088-1156](file://config/notifiers_test.go#L1088-L1156)
- [telegram.go:100-102](file://notify/telegram/telegram.go#L100-L102)
- [telegram_test.go:67-89](file://notify/telegram/telegram_test.go#L67-L89)

## 结论
Alertmanager 的 Telegram 集成通过简洁的配置与稳健的实现，提供了可靠的消息通知能力。其特性包括：
- 支持 Bot Token 与 Chat ID 的文件注入，满足安全与运维需求
- 提供默认与 HTML 两种解析模式，兼顾兼容性与富文本能力
- 在长度与错误方面具备明确的限制与回退策略
- 可通过 http_config 与 parse_mode 等配置灵活适配不同场景

## 附录

### A. Bot Token 获取与配置步骤
- 创建 Bot 并获取 Token：参考官方文档
- 在配置中选择以下方式之一：
  - 直接配置 bot_token
  - 配置 bot_token_file 指向包含 Token 的文件
- 与 Chat ID 配置互斥：二选一（chat_id 或 chat_id_file）
- 可选：设置 parse_mode 为 MarkdownV2/Markdown/HTML 或空字符串

章节来源
- [configuration.md:1769-1807](file://docs/configuration.md#L1769-L1807)
- [integrations.md:25](file://docs/integrations.md#L25)

### B. 私聊、频道订阅与群组管理
- 私聊：直接使用用户或私聊的 Chat ID
- 频道：使用频道的 Chat ID（需先将 Bot 添加为管理员）
- 群组：使用群组的 Chat ID（Bot 需在群组中具有发送权限）
- 注意：Chat ID 可通过文件注入，便于在多环境间切换

章节来源
- [configuration.md:1769-1807](file://docs/configuration.md#L1769-L1807)
- [telegram.go:154-167](file://notify/telegram/telegram.go#L154-L167)

### C. 消息发送、编辑与删除
- 发送：使用 sendMessage 接口，支持禁用通知与网页预览
- 编辑与删除：当前实现未提供编辑/删除接口；如需该能力，可在上游库支持后扩展

章节来源
- [telegram.go:115-126](file://notify/telegram/telegram.go#L115-L126)

### D. 格式化支持与限制
- 支持模式：MarkdownV2、Markdown、HTML、空字符串（纯文本）
- HTML 模式会进行字符转义；默认模式不转义
- 超长文本处理：默认模式截断；HTML 模式替换为提示文本

章节来源
- [configuration.md:1800-1802](file://docs/configuration.md#L1800-L1802)
- [telegram.go:84-103](file://notify/telegram/telegram.go#L84-L103)

### E. 媒体文件、键盘按钮与内联键盘
- 当前实现未包含媒体文件发送、自定义键盘与内联键盘功能
- 如需扩展，可基于 telebot 客户端能力增加相应接口与配置项

章节来源
- [telegram.go:115-126](file://notify/telegram/telegram.go#L115-L126)

### F. 安全配置建议
- 使用 bot_token_file 存储 Token，避免明文写入配置
- 严格控制 Chat ID 文件权限，仅允许运行用户访问
- 结合 http_config 设置合理的超时与代理策略
- 定期轮换 Token 并监控发送失败日志

章节来源
- [configuration.md:1779-1789](file://docs/configuration.md#L1779-L1789)
- [telegram.go:143-167](file://notify/telegram/telegram.go#L143-L167)