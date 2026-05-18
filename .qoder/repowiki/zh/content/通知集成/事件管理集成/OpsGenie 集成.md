# OpsGenie 集成

<cite>
**本文引用的文件**
- [opsgenie.go](file://notify/opsgenie/opsgenie.go)
- [notifiers.go](file://config/notifiers.go)
- [configuration.md](file://docs/configuration.md)
- [default.tmpl](file://template/default.tmpl)
- [conf.opsgenie-default-apikey.yml](file://config/testdata/conf.opsgenie-default-apikey.yml)
- [conf.opsgenie-both-file-and-apikey.yml](file://config/testdata/conf.opsgenie-both-file-and-apikey.yml)
- [conf.opsgenie-no-apikey.yml](file://config/testdata/conf.opsgenie-no-apikey.yml)
- [conf.opsgenie-default-apikey-old-team.yml](file://config/testdata/conf.opsgenie-default-apikey-old-team.yml)
- [opsgenie_test.go](file://notify/opsgenie/opsgenie_test.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向在 Alertmanager 中集成 OpsGenie 事件管理平台的工程实践，系统性说明以下内容：
- 如何配置并使用 OpsGenie API Key（内联或从文件读取）
- 事件创建、更新与关闭的 API 调用流程与行为
- 优先级（P1-P4/P5）设置、团队与标签配置
- 事件详情模板系统、默认模板与多语言支持思路
- 自定义字段与扩展字段的使用边界
- 限流处理、超时与重试机制
- 故障排查、性能优化与最佳实践

## 项目结构
与 OpsGenie 集成相关的核心位置如下：
- 配置模型与校验：config/notifiers.go
- 通知器实现：notify/opsgenie/opsgenie.go
- 文档与配置说明：docs/configuration.md
- 默认模板：template/default.tmpl
- 测试数据与用例：config/testdata/*.yml
- 单元测试：notify/opsgenie/opsgenie_test.go

```mermaid
graph TB
subgraph "配置层"
CFG["配置模型<br/>config/notifiers.go"]
DOC["配置文档<br/>docs/configuration.md"]
TPL["默认模板<br/>template/default.tmpl"]
end
subgraph "通知实现层"
NTF["OpsGenie 通知器<br/>notify/opsgenie/opsgenie.go"]
end
subgraph "测试与示例"
TDATA["测试配置样例<br/>config/testdata/*.yml"]
TUNIT["单元测试<br/>notify/opsgenie/opsgenie_test.go"]
end
CFG --> NTF
DOC --> CFG
TPL --> NTF
TDATA --> CFG
TDATA --> NTF
TUNIT --> NTF
```

图表来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [opsgenie.go:48-116](file://notify/opsgenie/opsgenie.go#L48-L116)
- [configuration.md:1318-1374](file://docs/configuration.md#L1318-L1374)
- [default.tmpl:44-55](file://template/default.tmpl#L44-L55)
- [opsgenie_test.go:1-110](file://notify/opsgenie/opsgenie_test.go#L1-L110)

章节来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [opsgenie.go:48-116](file://notify/opsgenie/opsgenie.go#L48-L116)
- [configuration.md:1318-1374](file://docs/configuration.md#L1318-L1374)
- [default.tmpl:44-55](file://template/default.tmpl#L44-L55)
- [opsgenie_test.go:1-110](file://notify/opsgenie/opsgenie_test.go#L1-L110)

## 核心组件
- 配置模型与校验
  - OpsGenieConfig：包含 API Key/文件、API 基础 URL、消息/描述/来源模板、详情键值对、响应者列表、标签、备注、优先级、是否更新已存在告警、实体域、动作列表、HTTP 客户端配置等。
  - 校验规则：API Key 与 API Key 文件二选一；响应者至少指定 id/username/name 其中一个；响应者类型必须为 team、teams、user、escalation 或 schedule；不支持旧版 teams 字段。
- 通知器实现
  - Notifier：封装 HTTP 客户端、Retrier（针对 429 限流重试）、模板引擎与日志。
  - Notify：根据分组状态决定创建/关闭请求，并可选择更新消息与描述。
  - createRequests：生成请求体、解析模板、拼装响应者（含 teams 扩展）、设置 Authorization 头。
- 默认模板
  - 提供默认的 message、description、source 模板，便于直接使用或二次定制。

章节来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [opsgenie.go:48-116](file://notify/opsgenie/opsgenie.go#L48-L116)
- [default.tmpl:44-55](file://template/default.tmpl#L44-L55)

## 架构总览
下图展示 Alertmanager 到 OpsGenie 的调用路径与关键处理点：

```mermaid
sequenceDiagram
participant AM as "Alertmanager"
participant N as "OpsGenie 通知器"
participant OG as "OpsGenie API"
AM->>N : "Notify(ctx, alerts...)"
N->>N : "createRequests(ctx, alerts...)"
alt "告警状态为已恢复"
N->>OG : "POST /v2/alerts/{alias}/close?identifierType=alias"
else "告警状态为触发或持续"
N->>OG : "POST /v2/alerts"
opt "开启更新现有告警"
N->>OG : "PUT /v2/alerts/{alias}/message"
N->>OG : "PUT /v2/alerts/{alias}/description"
end
end
OG-->>N : "HTTP 响应码 + Body"
N->>N : "Retrier 检查(429 等)"
N-->>AM : "返回是否重试 + 错误信息"
```

图表来源
- [opsgenie.go:96-116](file://notify/opsgenie/opsgenie.go#L96-L116)
- [opsgenie.go:131-298](file://notify/opsgenie/opsgenie.go#L131-L298)

## 详细组件分析

### 配置模型与校验（OpsGenieConfig）
- 关键字段
  - api_key / api_key_file：API Key 内联或文件读取，二者互斥
  - api_url：API 基础 URL，默认值来自全局配置
  - message/description/source：模板字符串，用于生成消息正文、描述与来源
  - details：键值对详情，会合并 common_labels
  - responders：响应者数组，支持 id/name/username 任一或组合，type 必须为 team、teams、user、escalation、schedule
  - tags/note/priority/entity/actions：标签、备注、优先级、实体域、动作列表
  - update_alerts：是否更新已有告警的消息与描述
  - http_config：HTTP 客户端配置
- 校验要点
  - API Key 与 API Key 文件不能同时配置
  - 响应者必须至少提供 id/username/name 之一
  - 响应者类型必须匹配允许集合
  - 不再支持旧版 teams 字段（将报错）

```mermaid
classDiagram
class OpsGenieConfig {
+NotifierConfig
+HTTPConfig
+APIKey
+APIKeyFile
+APIURL
+Message
+Description
+Source
+Details
+Entity
+Responders[]
+Actions
+Tags
+Note
+Priority
+UpdateAlerts
}
class OpsGenieConfigResponder {
+ID
+Name
+Username
+Type
}
OpsGenieConfig --> OpsGenieConfigResponder : "包含多个"
```

图表来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)

章节来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [configuration.md:1318-1374](file://docs/configuration.md#L1318-L1374)

### 通知器实现（Notifier）
- 初始化
  - 基于 HTTP 客户端配置创建带追踪的 HTTP 客户端
  - Retrier 针对 429 Too Many Requests 启用自动重试
- Notify
  - 从上下文提取分组键，准备模板数据
  - 根据告警状态创建/关闭请求，必要时追加更新消息与描述请求
  - 设置 Content-Type 与 Authorization 头
- createRequests
  - 解析模板，限制消息长度（最多 130 个 Unicode 符号）
  - 组装 responders（支持 teams 类型的逗号分隔展开）
  - 设置 tags/note/priority/entity/actions 等字段
  - 从 api_key 或 api_key_file 读取密钥并去除空白字符

```mermaid
flowchart TD
Start(["进入 createRequests"]) --> Extract["提取分组键<br/>准备模板数据"]
Extract --> Decide{"告警状态？"}
Decide --> |已恢复| ClosePath["构造关闭请求<br/>/v2/alerts/{alias}/close"]
Decide --> |触发/持续| CreatePath["构造创建请求<br/>/v2/alerts"]
CreatePath --> Responders["解析 responders<br/>支持 teams 展开"]
Responders --> Details["合并 details 与模板渲染"]
Details --> UpdateOpt{"是否启用 update_alerts？"}
UpdateOpt --> |是| UpdateMsg["PUT /v2/alerts/{alias}/message"]
UpdateOpt --> |是| UpdateDesc["PUT /v2/alerts/{alias}/description"]
UpdateOpt --> |否| SkipUpdate["跳过更新"]
ClosePath --> Key["读取 API Key 或 Key 文件"]
CreatePath --> Key
UpdateMsg --> Key
UpdateDesc --> Key
Key --> Headers["设置 Content-Type 与 Authorization"]
Headers --> End(["返回请求列表"])
```

图表来源
- [opsgenie.go:131-298](file://notify/opsgenie/opsgenie.go#L131-L298)

章节来源
- [opsgenie.go:48-116](file://notify/opsgenie/opsgenie.go#L48-L116)
- [opsgenie.go:131-298](file://notify/opsgenie/opsgenie.go#L131-L298)

### 模板系统与默认模板
- 默认模板
  - message：基于分组标签与状态生成主题
  - description：汇总 firing/resolved 告警详情
  - source：指向 Alertmanager 的外部访问地址
- 使用方式
  - 可通过配置覆盖 message/description/source 模板
  - details 会默认包含 common_labels，也可通过 details 显式覆盖或新增键值
- 多语言支持
  - 模板语法支持变量与函数，可通过自定义模板实现多语言文案
  - 注意：模板渲染失败会导致请求构建失败，需确保模板语法正确

章节来源
- [default.tmpl:44-55](file://template/default.tmpl#L44-L55)
- [configuration.md:1318-1374](file://docs/configuration.md#L1318-L1374)

### API 调用流程与行为
- 创建告警
  - 方法：POST /v2/alerts
  - 请求头：Content-Type: application/json；Authorization: GenieKey <api_key>
  - 主要字段：alias（由分组键哈希生成）、message、description、details、source、responders、tags、note、priority、entity、actions
- 更新现有告警（可选）
  - 当 update_alerts=true 时，发送 PUT 请求更新 message 与 description
  - 路径：/v2/alerts/{alias}/message 与 /v2/alerts/{alias}/description
  - identifierType=alias
- 关闭告警
  - 方法：POST /v2/alerts/{alias}/close?identifierType=alias
  - 请求体：source

章节来源
- [opsgenie.go:157-274](file://notify/opsgenie/opsgenie.go#L157-L274)

### 优先级、团队与标签配置
- 优先级（priority）
  - 支持 P1、P2、P3、P4、P5（文档注释中提及 P1-P4/P5）
  - 通过配置项 priority 模板化传入
- 团队与响应者（responders）
  - 支持 team、teams、user、escalation、schedule
  - teams 类型支持在 name 中以逗号分隔多个团队名，内部自动展开为多个响应者
  - 响应者至少提供 id/username/name 之一
- 标签（tags）
  - 通过逗号分隔的模板字符串配置
  - 渲染后拆分为字符串数组写入请求体

章节来源
- [configuration.md:1359-1370](file://docs/configuration.md#L1359-L1370)
- [notifiers.go:748-792](file://config/notifiers.go#L748-L792)
- [opsgenie.go:183-225](file://notify/opsgenie/opsgenie.go#L183-L225)

### 自定义字段与扩展字段
- details
  - 默认包含 common_labels，可叠加自定义键值
  - 通过 details 映射覆盖或新增键值
- 自定义字段边界
  - 与 OpsGenie 平台字段保持一致，避免与保留字段冲突
  - 若使用其他平台（如 VictorOps），其自定义字段与 OpsGenie 不同，请勿混用

章节来源
- [notifiers.go:738-738](file://config/notifiers.go#L738-L738)
- [opsgenie_test.go:143-203](file://notify/opsgenie/opsgenie_test.go#L143-L203)

### API 限流、超时与重试
- 限流与重试
  - Retrier 对 HTTP 429 进行自动重试
  - 重试策略基于状态码检查，结合通知器内部逻辑决定是否再次尝试
- 超时设置
  - HTTP 客户端配置由 http_config 控制
  - 文档中未提供独立的 timeout 字段；若需限制单次请求耗时，应在 http_config 中设置
- 最佳实践
  - 将 group_interval 设为足够长的时间，减少重复告警的频繁创建
  - 在 http_config 中合理设置连接与读写超时，避免阻塞

章节来源
- [opsgenie.go:48-61](file://notify/opsgenie/opsgenie.go#L48-L61)
- [configuration.md:1372-1374](file://docs/configuration.md#L1372-L1374)

### 配置示例与约束
- 示例配置
  - 全局 API Key 与接收器配置示例
  - API Key 与 Key 文件同时配置示例（应报错）
  - 无 API Key 示例（应报错）
  - 旧版 teams 字段示例（应报错）
- 约束
  - api_key 与 api_key_file 二选一
  - 响应者至少提供 id/username/name 之一
  - 响应者类型必须为 team、teams、user、escalation、schedule
  - 不再支持 teams 字段

章节来源
- [conf.opsgenie-default-apikey.yml:1-25](file://config/testdata/conf.opsgenie-default-apikey.yml#L1-L25)
- [conf.opsgenie-both-file-and-apikey.yml:1-26](file://config/testdata/conf.opsgenie-both-file-and-apikey.yml#L1-L26)
- [conf.opsgenie-no-apikey.yml:1-17](file://config/testdata/conf.opsgenie-no-apikey.yml#L1-L17)
- [conf.opsgenie-default-apikey-old-team.yml:1-17](file://config/testdata/conf.opsgenie-default-apikey-old-team.yml#L1-L17)
- [config_test.go:1012-1043](file://config/config_test.go#L1012-L1043)

## 依赖关系分析
- 组件耦合
  - Notifier 依赖配置模型、模板引擎、HTTP 客户端与 Retrier
  - 配置模型负责参数校验与默认值
- 外部依赖
  - OpsGenie API：遵循官方 API 文档的请求格式与字段
- 潜在风险
  - API Key 与 Key 文件冲突、响应者类型非法、teams 字段使用不当均会导致配置加载失败

```mermaid
graph LR
CFG["OpsGenieConfig<br/>config/notifiers.go"] --> NTF["Notifier<br/>notify/opsgenie/opsgenie.go"]
TPL["模板引擎<br/>template/default.tmpl"] --> NTF
HTTP["HTTP 客户端<br/>commoncfg"] --> NTF
RET["Retrier<br/>notify.Retrier"] --> NTF
NTF --> OG["OpsGenie API"]
```

图表来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [opsgenie.go:48-61](file://notify/opsgenie/opsgenie.go#L48-L61)

章节来源
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)
- [opsgenie.go:48-61](file://notify/opsgenie/opsgenie.go#L48-L61)

## 性能考量
- 分组策略
  - 合理设置 group_wait/group_interval/repeat_interval，降低重复告警的创建频率
- 模板复杂度
  - 避免在模板中进行重型计算，尽量使用预定义变量
- 请求批量化
  - 由于每次分组只生成一次请求，无需额外批量化
- 超时与并发
  - 在 http_config 中设置合理的超时时间，避免长时间阻塞
  - 结合 Alertmanager 的并发调度，控制整体吞吐

## 故障排查指南
- 常见错误与定位
  - API Key 与 Key 文件同时配置：加载配置时报错，提示仅能二选一
  - 无 API Key：加载配置时报错，提示未设置全局或内联 API Key
  - 响应者类型非法：类型不在允许集合内，需改为 team、teams、user、escalation、schedule
  - 响应者缺少必要字段：至少提供 id/username/name 之一
  - 旧版 teams 字段：不再支持 teams 字段，需改为 responders 数组
- 日志与调试
  - 使用 Notifier 的日志记录分组键与关键步骤
  - 在测试中验证模板渲染结果与请求体
- 重试与限流
  - 若出现 429，确认 Retrier 是否生效；必要时调整 group_interval 以降低请求密度

章节来源
- [config_test.go:1012-1043](file://config/config_test.go#L1012-L1043)
- [opsgenie_test.go:39-54](file://notify/opsgenie/opsgenie_test.go#L39-L54)
- [opsgenie_test.go:56-98](file://notify/opsgenie/opsgenie_test.go#L56-L98)

## 结论
通过上述配置与实现细节，Alertmanager 可稳定地将告警事件投递至 OpsGenie。建议在生产环境中：
- 明确 API Key 管理策略（内联或文件）
- 合理设置分组与间隔，避免频繁创建/更新
- 使用模板统一消息风格，必要时引入多语言
- 严格遵守响应者类型与字段约束，避免配置错误
- 配置合适的 HTTP 超时与重试策略，提升稳定性

## 附录
- 配置字段速览（节选）
  - api_key / api_key_file：API Key 来源
  - api_url：API 基础 URL
  - message / description / source：模板化字段
  - details：键值对详情
  - responders：响应者数组（team/teams/user/escalation/schedule）
  - tags / note / priority / entity / actions：标签、备注、优先级、实体域、动作
  - update_alerts：是否更新已有告警
  - http_config：HTTP 客户端配置

章节来源
- [configuration.md:1318-1374](file://docs/configuration.md#L1318-L1374)
- [notifiers.go:726-792](file://config/notifiers.go#L726-L792)