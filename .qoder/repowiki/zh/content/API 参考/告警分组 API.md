# 告警分组 API

<cite>
**本文引用的文件**
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go)
- [api/v2/models/alert_group.go](file://api/v2/models/alert_group.go)
- [api/v2/models/alert_groups.go](file://api/v2/models/alert_groups.go)
- [api/v2/models/receiver.go](file://api/v2/models/receiver.go)
- [api/v2/models/label_set.go](file://api/v2/models/label_set.go)
- [api/v2/models/gettable_alert.go](file://api/v2/models/gettable_alert.go)
- [api/v2/models/alert.go](file://api/v2/models/alert.go)
- [api/v2/models/alert_status.go](file://api/v2/models/alert_status.go)
- [api/v2/api.go](file://api/v2/api.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 Alertmanager 的告警分组 API，聚焦于 /alerts/groups 端点的功能与使用方法。内容涵盖：
- 查询参数详解（active、inhibited、muted、silenced、filter、receiver）
- 告警分组的概念与算法（基于标签分组）
- 返回结构说明（分组标签、接收器、告警列表）
- 请求/响应示例路径（以源码路径代替具体示例）
- Web UI 展示逻辑与交互要点
- 最佳实践与性能建议
- 分组与路由配置的关系

## 项目结构
该 API 由 OpenAPI/Swagger 自动生成的路由层与模型层组成，并通过服务端处理器对接到业务实现。

```mermaid
graph TB
subgraph "API 路由层"
R["get_alert_groups.go<br/>注册 /alerts/groups 路由"]
P["get_alert_groups_parameters.go<br/>解析与校验查询参数"]
S["get_alert_groups_responses.go<br/>定义响应类型与状态码"]
end
subgraph "模型层"
AG["alert_group.go<br/>单个分组结构"]
AGS["alert_groups.go<br/>分组数组"]
REC["receiver.go<br/>接收器"]
LS["label_set.go<br/>标签集合"]
GA["gettable_alert.go<br/>可获取的告警"]
A["alert.go<br/>基础告警信息"]
AS["alert_status.go<br/>告警状态"]
end
subgraph "处理器"
H["api.go<br/>getAlertGroupsHandler 实现"]
end
R --> P --> H
H --> AGS
AGS --> AG
AG --> GA
AG --> REC
GA --> A
GA --> AS
AG --> LS
```

图表来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go:46-50](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go#L46-L50)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:62-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L62-L100)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:38-76](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L38-L76)
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)
- [api/v2/api.go:399-405](file://api/v2/api.go#L399-L405)

章节来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go:46-50](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go#L46-L50)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:62-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L62-L100)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)

## 核心组件
- 路由与处理器
  - /alerts/groups 路由由生成文件注册，处理器在服务端实现中完成具体逻辑。
- 查询参数绑定与校验
  - 参数包括 active、inhibited、muted、silenced（布尔，默认均为 true）、filter（数组，多值）、receiver（字符串）。
- 响应模型
  - 成功响应为 200，载荷类型为 AlertGroups（分组数组），每个分组包含 labels、receiver、alerts 字段。

章节来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go:46-50](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go#L46-L50)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:62-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L62-L100)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:38-76](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L38-L76)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)

## 架构总览
下图展示了从 HTTP 请求到响应输出的关键流程。

```mermaid
sequenceDiagram
participant C as "客户端"
participant G as "路由层<br/>GetAlertGroups"
participant B as "参数绑定/校验<br/>GetAlertGroupsParams"
participant H as "处理器<br/>getAlertGroupsHandler"
participant M as "模型<br/>AlertGroups"
C->>G : "GET /alerts/groups?active=&inhibited=&muted=&silenced=&filter=&receiver="
G->>B : "BindValidRequest()"
B-->>G : "参数对象(含默认值)"
G->>H : "Handle(params)"
H-->>M : "构造 AlertGroups"
H-->>G : "返回响应体"
G-->>C : "200 OK + JSON"
```

图表来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go:56-71](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go#L56-L71)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:106-145](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L106-L145)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/api.go:399-405](file://api/v2/api.go#L399-L405)

## 详细组件分析

### 查询参数详解
- active
  - 作用：是否包含“活跃”告警。
  - 默认值：true。
  - 影响：false 时仅返回被抑制或静默的告警分组。
- inhibited
  - 作用：是否包含“被抑制”告警。
  - 默认值：true。
  - 影响：false 时过滤掉被抑制的告警。
- muted
  - 作用：是否包含“被静默（静默或抑制）”的告警分组。
  - 默认值：true。
  - 影响：false 时排除整个被静默的分组。
- silenced
  - 作用：是否包含“被静默”告警。
  - 默认值：true。
  - 影响：false 时过滤掉静默的告警。
- filter
  - 作用：匹配器表达式，用于筛选告警分组；可重复传入多个。
  - 示例路径：[匹配器语法参考](file://api/v2/models/matcher.go)
- receiver
  - 作用：按接收器名称正则匹配过滤。
  - 示例路径：[接收器模型:31-39](file://api/v2/models/receiver.go#L31-L39)

章节来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:66-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L66-L100)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)

### 返回结构说明
- 响应体类型：AlertGroups（分组数组）
- 单个分组结构：AlertGroup
  - labels：分组标签（LabelSet）
  - receiver：接收器（Receiver）
  - alerts：该分组内的告警数组（GettableAlert[]）

```mermaid
classDiagram
class AlertGroups {
"+[]AlertGroup"
}
class AlertGroup {
"+[]GettableAlert alerts"
"+LabelSet labels"
"+Receiver receiver"
}
class GettableAlert {
"+LabelSet annotations"
"+DateTime endsAt"
"+string fingerprint"
"+[]Receiver receivers"
"+DateTime startsAt"
"+AlertStatus status"
"+DateTime updatedAt"
"+Alert Alert"
}
class Receiver {
"+string name"
}
class LabelSet {
"+map[string]string"
}
class Alert {
"+URI generatorURL"
"+LabelSet labels"
}
class AlertStatus {
"+[]string inhibitedBy"
"+[]string mutedBy"
"+[]string silencedBy"
"+string state"
}
AlertGroups --> AlertGroup
AlertGroup --> GettableAlert
AlertGroup --> Receiver
AlertGroup --> LabelSet
GettableAlert --> Alert
GettableAlert --> AlertStatus
GettableAlert --> Receiver
Alert --> LabelSet
```

图表来源
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

章节来源
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

### 处理流程与算法（概念性）
- 分组算法（概念说明）
  - 基于告警标签进行分组：相同标签组合的告警归为一组。
  - 每个分组包含一个 receiver 字段，表示该分组最终发送通知的接收器。
  - 过滤策略：根据 active/inhibited/muted/silenced/filter/receiver 参数决定是否包含某条告警或某个分组。
- 处理流程（概念说明）
  - 读取内存中的告警存储
  - 应用过滤器（标签匹配、接收器匹配、状态过滤）
  - 按标签聚合为分组
  - 组装响应体并返回

```mermaid
flowchart TD
Start(["开始"]) --> Read["读取告警存储"]
Read --> ApplyFilters["应用过滤器<br/>active/inhibited/muted/silenced/filter/receiver"]
ApplyFilters --> GroupByLabels["按标签分组"]
GroupByLabels --> BuildResp["组装响应体 AlertGroups"]
BuildResp --> End(["结束"])
```

（该图为概念流程示意，不直接映射具体源码文件）

### 请求/响应示例（示例路径）
- 请求示例
  - GET /alerts/groups?active=true&inhibited=true&muted=true&silenced=true
  - GET /alerts/groups?filter=alertname%3D"MyAlert"&filter=severity%3D"critical"&receiver=webhook
- 响应示例
  - 200 OK，Body: AlertGroups（数组）
  - 参考模型定义路径：
    - [分组数组模型:32-35](file://api/v2/models/alert_groups.go#L32-L35)
    - [分组模型:33-49](file://api/v2/models/alert_group.go#L33-L49)
    - [告警模型:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
    - [接收器模型:31-39](file://api/v2/models/receiver.go#L31-L39)
    - [标签集合模型:28-31](file://api/v2/models/label_set.go#L28-L31)
    - [基础告警模型:32-44](file://api/v2/models/alert.go#L32-L44)
    - [告警状态模型:32-53](file://api/v2/models/alert_status.go#L32-L53)

章节来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:66-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L66-L100)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)

### Web UI 显示逻辑与交互
- 显示逻辑
  - UI 通常以“分组”为单位展示，分组内列出告警列表。
  - 分组标签用于标识分组维度，接收器用于标识通知目标。
- 交互要点
  - 支持按接收器筛选、按标签过滤、切换是否显示静默/抑制/活跃告警。
  - 切换上述开关会触发重新请求 /alerts/groups 并刷新界面。

（本节为概念性说明，不直接分析具体源码文件）

### 分组与路由配置的关系
- 分组标签通常来源于告警的标签集合；接收器字段来自路由匹配结果。
- 路由配置决定了告警最终进入哪个接收器，从而影响分组归属。
- filter 参数可用于模拟路由匹配效果，便于前端或外部系统进行二次筛选。

（本节为概念性说明，不直接分析具体源码文件）

## 依赖分析
- 路由层依赖参数绑定与响应定义
- 处理器依赖模型层数据结构
- 模型层之间存在组合关系：AlertGroup 包含多个 GettableAlert；GettableAlert 组合了 Alert 与 AlertStatus

```mermaid
graph LR
R["get_alert_groups.go"] --> P["get_alert_groups_parameters.go"]
R --> S["get_alert_groups_responses.go"]
H["api.go<br/>getAlertGroupsHandler"] --> AGS["alert_groups.go"]
AGS --> AG["alert_group.go"]
AG --> GA["gettable_alert.go"]
GA --> A["alert.go"]
GA --> AS["alert_status.go"]
AG --> REC["receiver.go"]
GA --> REC
AG --> LS["label_set.go"]
```

图表来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups.go:46-50](file://api/v2/restapi/operations/alertgroup/get_alert_groups.go#L46-L50)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:62-100](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L62-L100)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:38-76](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L38-L76)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/api.go:399-405](file://api/v2/api.go#L399-L405)

章节来源
- [api/v2/models/alert_group.go:33-49](file://api/v2/models/alert_group.go#L33-L49)
- [api/v2/models/gettable_alert.go:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
- [api/v2/models/alert_status.go:32-53](file://api/v2/models/alert_status.go#L32-L53)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/alert.go:32-44](file://api/v2/models/alert.go#L32-L44)
- [api/v2/models/alert_groups.go:32-35](file://api/v2/models/alert_groups.go#L32-L35)

## 性能考量
- 查询参数优化
  - 合理使用 filter 与 receiver，缩小初始数据集。
  - 在不需要时关闭 active/inhibited/muted/silenced，减少聚合与序列化开销。
- 分页与限流
  - 对大量告警场景，建议配合分页或限制时间窗口。
- 缓存策略
  - 对静态或低频变更的数据，可在网关或应用层做缓存（需注意一致性）。
- 响应体积控制
  - 避免不必要的字段传输，保持默认参数最小化。

（本节为通用性能建议，不直接分析具体源码文件）

## 故障排查指南
- 常见错误
  - 400 错误：参数类型不正确或校验失败（例如布尔值非法）。
  - 500 错误：内部处理异常。
- 定位方法
  - 查看响应体中的错误信息（400 响应）。
  - 检查参数绑定逻辑与默认值设置。
- 相关源码位置
  - 参数绑定与校验：[参数绑定入口:106-145](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L106-L145)
  - 响应定义与状态码：[响应定义:38-76](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L38-L76)、[错误响应:86-119](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L86-L119)、[内部错误:129-162](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L129-L162)

章节来源
- [api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go:106-145](file://api/v2/restapi/operations/alertgroup/get_alert_groups_parameters.go#L106-L145)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:38-76](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L38-L76)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:86-119](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L86-L119)
- [api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go:129-162](file://api/v2/restapi/operations/alertgroup/get_alert_groups_responses.go#L129-L162)

## 结论
- /alerts/groups 提供了灵活的告警分组查询能力，支持按状态、接收器与标签进行过滤。
- 返回结构清晰，便于前端渲染与交互。
- 实践中应结合路由配置与过滤参数，合理控制响应规模，提升性能与用户体验。

## 附录
- 关键实现入口
  - 处理器实现：[getAlertGroupsHandler:399-405](file://api/v2/api.go#L399-L405)
- 模型参考
  - [分组数组模型:32-35](file://api/v2/models/alert_groups.go#L32-L35)
  - [分组模型:33-49](file://api/v2/models/alert_group.go#L33-L49)
  - [告警模型:33-70](file://api/v2/models/gettable_alert.go#L33-L70)
  - [接收器模型:31-39](file://api/v2/models/receiver.go#L31-L39)
  - [标签集合模型:28-31](file://api/v2/models/label_set.go#L28-L31)
  - [基础告警模型:32-44](file://api/v2/models/alert.go#L32-L44)
  - [告警状态模型:32-53](file://api/v2/models/alert_status.go#L32-L53)