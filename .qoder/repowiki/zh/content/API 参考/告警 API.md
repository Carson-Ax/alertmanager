# 告警 API

<cite>
**本文引用的文件**
- [api/v2/restapi/operations/alert/get_alerts.go](file://api/v2/restapi/operations/alert/get_alerts.go)
- [api/v2/restapi/operations/alert/post_alerts.go](file://api/v2/restapi/operations/alert/post_alerts.go)
- [api/v2/restapi/operations/alert/get_alerts_parameters.go](file://api/v2/restapi/operations/alert/get_alerts_parameters.go)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go](file://api/v2/restapi/operations/alert/post_alerts_parameters.go)
- [api/v2/restapi/operations/alert/get_alerts_responses.go](file://api/v2/restapi/operations/alert/get_alerts_responses.go)
- [api/v2/restapi/operations/alert/post_alerts_responses.go](file://api/v2/restapi/operations/alert/post_alerts_responses.go)
- [api/v2/models/gettable_alert.go](file://api/v2/models/gettable_alert.go)
- [api/v2/models/postable_alert.go](file://api/v2/models/postable_alert.go)
- [api/v2/models/alert.go](file://api/v2/models/alert.go)
- [api/v2/models/alert_status.go](file://api/v2/models/alert_status.go)
- [alert/state.go](file://alert/state.go)
- [alert/status.go](file://alert/status.go)
- [types/types.go](file://types/types.go)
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
本文件为 Alertmanager 的告警 API 提供完整、可操作的技术文档，聚焦于 /alerts 端点的 GET 与 POST 方法。内容覆盖：
- GET 查询参数详解与组合影响
- POST 请求体结构与校验规则
- 告警对象模型差异（gettableAlert 与 postableAlert）
- 告警状态（unprocessed、active、suppressed）的语义与转换条件
- 生命周期与状态管理机制
- 丰富的请求/响应示例路径与最佳实践

## 项目结构
与 /alerts API 相关的核心位置如下：
- 路由与处理器：api/v2/restapi/operations/alert
- 模型定义：api/v2/models
- 告警状态常量与结构：alert/state.go、alert/status.go、types/types.go

```mermaid
graph TB
subgraph "API 层"
GA["GET /alerts<br/>路由与参数绑定"]
PA["POST /alerts<br/>路由与参数绑定"]
end
subgraph "模型层"
MGA["GettableAlert<br/>响应模型"]
MLA["Alert<br/>通用告警模型"]
MAS["AlertStatus<br/>状态模型"]
PGA["PostableAlert<br/>请求模型"]
end
GA --> MGA
GA --> MAS
GA --> MLA
PA --> PGA
PGA --> MLA
```

图表来源
- [api/v2/restapi/operations/alert/get_alerts.go:46-50](file://api/v2/restapi/operations/alert/get_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/post_alerts.go:46-50](file://api/v2/restapi/operations/alert/post_alerts.go#L46-L50)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

章节来源
- [api/v2/restapi/operations/alert/get_alerts.go:46-50](file://api/v2/restapi/operations/alert/get_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/post_alerts.go:46-50](file://api/v2/restapi/operations/alert/post_alerts.go#L46-L50)

## 核心组件
- GET /alerts
  - 支持多参数过滤与筛选，返回一组 gettableAlert 对象。
  - 默认包含 active、inhibited、silenced、unprocessed 四类告警。
- POST /alerts
  - 接收一组 postableAlert，创建新告警并进入处理流程。

章节来源
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:32-100](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L32-L100)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:35-56](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L35-L56)

## 架构总览
下图展示 /alerts API 的关键交互：客户端请求经由路由与参数绑定，调用业务逻辑后返回标准响应模型。

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "路由处理器"
participant P as "参数绑定器"
participant S as "服务实现"
participant M as "模型(响应/请求)"
C->>R : "GET /alerts?active=&inhibited=&silenced=&unprocessed=&filter=&receiver="
R->>P : "BindValidRequest()"
P-->>R : "GetAlertsParams"
R->>S : "Handle(params)"
S-->>R : "GettableAlerts"
R-->>C : "200 OK + GettableAlerts"
C->>R : "POST /alerts {alerts : [...]} "
R->>P : "BindValidRequest()"
P-->>R : "PostAlertsParams{Alerts}"
R->>S : "Handle(params)"
S-->>R : "OK"
R-->>C : "200 OK"
```

图表来源
- [api/v2/restapi/operations/alert/get_alerts.go:56-71](file://api/v2/restapi/operations/alert/get_alerts.go#L56-L71)
- [api/v2/restapi/operations/alert/post_alerts.go:56-71](file://api/v2/restapi/operations/alert/post_alerts.go#L56-L71)
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:102-145](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L102-L145)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)
- [api/v2/restapi/operations/alert/get_alerts_responses.go:30-76](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L30-L76)
- [api/v2/restapi/operations/alert/post_alerts_responses.go:28-51](file://api/v2/restapi/operations/alert/post_alerts_responses.go#L28-L51)

## 详细组件分析

### GET /alerts 查询参数详解
- active
  - 类型：布尔
  - 默认值：true
  - 作用：是否包含“活动”告警；false 则排除活动告警，仅返回被抑制或静默的告警。
- inhibited
  - 类型：布尔
  - 默认值：true
  - 作用：是否包含“被抑制”告警；false 则排除抑制告警。
- silenced
  - 类型：布尔
  - 默认值：true
  - 作用：是否包含“被静默”告警；false 则排除静默告警。
- unprocessed
  - 类型：布尔
  - 默认值：true
  - 作用：是否包含“未处理”告警；false 则排除未处理告警。
- filter
  - 类型：字符串数组（多值）
  - 作用：匹配器表达式，用于按标签/注解筛选告警；可重复传入多个表达式，表示“与”关系。
- receiver
  - 类型：字符串
  - 作用：按接收器名称进行正则匹配，筛选对应告警。

参数组合影响（基于默认值与布尔开关）：
- 当 active=false 时，即使 inhibited=true 与 silenced=true，也不会返回活动告警。
- 当 unprocessed=false 时，不会返回尚未进入常规处理流程的告警。
- filter 与 receiver 可与上述开关共同使用，进一步缩小结果集。

章节来源
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:32-100](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L32-L100)
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:102-145](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L102-L145)

### GET /alerts 响应模型与示例
- 响应体类型：gettableAlert 数组
- 关键字段（节选）：
  - labels、annotations、generatorURL（来自通用 Alert 模型）
  - startsAt、endsAt、updatedAt（时间戳）
  - receivers（接收器列表）
  - status.state（状态枚举：unprocessed、active、suppressed）
  - status.silencedBy、status.inhibitedBy（关联标识）
  - fingerprint（指纹）

请求/响应示例路径（不直接展示内容，仅给出定位）：
- 示例：GET /alerts?active=true&inhibited=true&silenced=true&unprocessed=true
  - 定位：[api/v2/restapi/operations/alert/get_alerts_responses.go:30-76](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L30-L76)
- 示例：GET /alerts?receiver=team-X
  - 定位：[api/v2/restapi/operations/alert/get_alerts_parameters.go:84-93](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L84-L93)
- 示例：GET /alerts?filter=alertname%3D"MyAlert"&filter=severity%3D"critical"
  - 定位：[api/v2/restapi/operations/alert/get_alerts_parameters.go:72-76](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L72-L76)

章节来源
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)
- [api/v2/restapi/operations/alert/get_alerts_responses.go:30-76](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L30-L76)

### POST /alerts 请求体与校验
- 请求体：postableAlert 数组
- 关键字段（节选）：
  - labels、annotations、generatorURL（来自通用 Alert 模型）
  - startsAt、endsAt（可选时间戳）
- 校验规则：
  - labels 必填且需通过 LabelSet 校验
  - 时间戳格式需符合日期时间规范
  - annotations、startsAt、endsAt 可为空（可选）

请求/响应示例路径（不直接展示内容，仅给出定位）：
- 示例：POST /alerts { "alerts": [{ "labels": {...}, "annotations": {...}, "generatorURL": "...", "startsAt": "...", "endsAt": "..." }] }
  - 定位：[api/v2/restapi/operations/alert/post_alerts_parameters.go:43-56](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L43-L56)
  - 定位：[api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
  - 定位：[api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)

章节来源
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:43-56](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L43-L56)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)

### gettableAlert 与 postableAlert 的区别
- 共同点
  - 都由通用 Alert 模型组成（labels、annotations、generatorURL 等）
- 差异点
  - gettableAlert：用于响应，包含状态、时间戳、接收器等只读信息
  - postableAlert：用于请求，允许省略部分时间戳字段，便于快速上报

```mermaid
classDiagram
class Alert {
+URI generatorURL
+LabelSet labels
}
class PostableAlert {
+LabelSet annotations
+DateTime startsAt
+DateTime endsAt
}
class GettableAlert {
+LabelSet annotations
+DateTime startsAt
+DateTime endsAt
+DateTime updatedAt
+string fingerprint
+Receiver[] receivers
+AlertStatus status
}
class AlertStatus {
+string state
+string[] silencedBy
+string[] inhibitedBy
}
PostableAlert --> Alert : "组合"
GettableAlert --> Alert : "组合"
GettableAlert --> AlertStatus : "包含"
```

图表来源
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

章节来源
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

### 告警状态与转换条件
- 状态枚举
  - unprocessed：未处理
  - active：活动
  - suppressed：被抑制或被静默（统称为“抑制态”）
- 状态来源
  - AlertStatus.state
  - AlertStatus.silencedBy、AlertStatus.inhibitedBy 记录触发该状态的相关标识
- 状态常量与结构
  - AlertState 定义了三种状态
  - AlertStatus 结构体承载状态与关联集合

```mermaid
stateDiagram-v2
[*] --> 未处理
未处理 --> 活动 : "满足激活条件"
未处理 --> 抑制态 : "被抑制/静默"
活动 --> 抑制态 : "被抑制/静默"
抑制态 --> 活动 : "解除抑制/静默"
抑制态 --> 未处理 : "重置状态"
```

图表来源
- [alert/state.go:16-24](file://alert/state.go#L16-L24)
- [alert/status.go:16-26](file://alert/status.go#L16-L26)
- [api/v2/models/alert_status.go:120-130](file://api/v2/models/alert_status.go#L120-L130)

章节来源
- [alert/state.go:16-24](file://alert/state.go#L16-L24)
- [alert/status.go:16-26](file://alert/status.go#L16-L26)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)
- [types/types.go:43-47](file://types/types.go#L43-L47)

### 告警生命周期与状态管理机制
- 生命周期阶段
  - 接收：POST /alerts 接收 postableAlert
  - 解析与校验：依据模型规则校验请求体
  - 分发：根据路由与配置分派到对应接收器
  - 状态演进：从 unprocessed 进入 active 或被转入 suppressed
  - 维护：根据静默与抑制规则更新 silencedBy/inhibitedBy
- 状态转换条件（概念性）
  - 未处理 → 活动：无抑制/静默且满足激活条件
  - 未处理 → 抑制态：存在抑制/静默
  - 抑制态 → 活动：抑制/静默解除
  - 抑制态 → 未处理：重置或清理

```mermaid
flowchart TD
A["接收 POST /alerts"] --> B["解析与校验"]
B --> C{"是否满足激活条件"}
C --> |是| D["状态=活动"]
C --> |否| E["状态=抑制态"]
D --> F["更新 receivers 与时间戳"]
E --> G["记录 silencedBy/inhibitedBy"]
F --> H["对外 GET /alerts 返回 gettableAlert"]
G --> H
```

图表来源
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

## 依赖关系分析
- 路由与参数绑定
  - GET/POST 路由分别在 operations/alert 下生成
  - 参数绑定器负责解析查询参数与请求体，并执行格式与必填校验
- 模型依赖
  - gettableAlert、postableAlert、alert、alertStatus 彼此组合关系明确
  - 状态常量与结构由 alert/state.go 与 alert/status.go 提供

```mermaid
graph LR
GA["GET /alerts 路由"] --> GAP["参数绑定器"]
PA["POST /alerts 路由"] --> PAP["参数绑定器"]
GAP --> GResp["响应模型: GettableAlerts"]
PAP --> PReq["请求模型: PostableAlerts"]
GResp --> M1["GettableAlert"]
M1 --> M2["Alert"]
M1 --> M3["AlertStatus"]
PReq --> M4["PostableAlert"]
M4 --> M2
```

图表来源
- [api/v2/restapi/operations/alert/get_alerts.go:46-50](file://api/v2/restapi/operations/alert/get_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/post_alerts.go:46-50](file://api/v2/restapi/operations/alert/post_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:102-145](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L102-L145)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

章节来源
- [api/v2/restapi/operations/alert/get_alerts.go:46-50](file://api/v2/restapi/operations/alert/get_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/post_alerts.go:46-50](file://api/v2/restapi/operations/alert/post_alerts.go#L46-L50)
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:102-145](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L102-L145)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)

## 性能考量
- 查询过滤建议
  - 使用 filter 与 receiver 精确筛选，减少响应体大小与前端渲染压力
  - 合理设置 active/inhibited/silenced/unprocessed 开关，避免一次性拉取过多数据
- 时间范围控制
  - 若需要历史数据，建议配合 startsAt/endsAt 等字段进行时间窗口限制（如适用）
- 批量上报
  - POST /alerts 支持批量告警，减少网络往返开销

## 故障排查指南
- GET /alerts 常见错误
  - 400 错误：查询参数格式不正确（如布尔值非法）
    - 参考：[api/v2/restapi/operations/alert/get_alerts_parameters.go:147-169](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L147-L169)
    - 响应：[api/v2/restapi/operations/alert/get_alerts_responses.go:78-119](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L78-L119)
  - 500 错误：服务器内部异常
    - 响应：[api/v2/restapi/operations/alert/get_alerts_responses.go:121-162](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L121-L162)
- POST /alerts 常见错误
  - 400 错误：请求体缺失或格式不正确（如 alerts 字段缺失或 JSON 解析失败）
    - 绑定与校验：[api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)
    - 响应：[api/v2/restapi/operations/alert/post_alerts_responses.go:53-94](file://api/v2/restapi/operations/alert/post_alerts_responses.go#L53-L94)
  - 500 错误：服务器内部异常
    - 响应：[api/v2/restapi/operations/alert/post_alerts_responses.go:96-137](file://api/v2/restapi/operations/alert/post_alerts_responses.go#L96-L137)

章节来源
- [api/v2/restapi/operations/alert/get_alerts_parameters.go:147-169](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L147-L169)
- [api/v2/restapi/operations/alert/get_alerts_responses.go:78-119](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L78-L119)
- [api/v2/restapi/operations/alert/post_alerts_parameters.go:62-100](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L62-L100)
- [api/v2/restapi/operations/alert/post_alerts_responses.go:53-94](file://api/v2/restapi/operations/alert/post_alerts_responses.go#L53-L94)

## 结论
- /alerts API 提供了灵活的查询与创建能力，结合多种过滤参数与模型差异，既能满足前端展示需求，也能支持高吞吐的告警上报。
- 明确的状态模型与常量定义为告警生命周期管理提供了清晰基础。
- 实践中建议优先使用 filter 与 receiver 精准筛选，合理设置状态开关，并在批量上报时注意请求体结构与时间戳约束。

## 附录
- 请求/响应示例定位（不含具体内容）
  - GET /alerts 基础示例：[api/v2/restapi/operations/alert/get_alerts_responses.go:30-76](file://api/v2/restapi/operations/alert/get_alerts_responses.go#L30-L76)
  - GET /alerts 指定接收器：[api/v2/restapi/operations/alert/get_alerts_parameters.go:84-93](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L84-L93)
  - GET /alerts 多匹配器：[api/v2/restapi/operations/alert/get_alerts_parameters.go:72-76](file://api/v2/restapi/operations/alert/get_alerts_parameters.go#L72-L76)
  - POST /alerts 请求体结构：[api/v2/restapi/operations/alert/post_alerts_parameters.go:43-56](file://api/v2/restapi/operations/alert/post_alerts_parameters.go#L43-L56)
  - POST /alerts 模型字段：[api/v2/models/postable_alert.go:32-49](file://api/v2/models/postable_alert.go#L32-L49)