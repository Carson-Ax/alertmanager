# 静默 API

<cite>
**本文引用的文件**
- [api/v2/models/gettable_silence.go](file://api/v2/models/gettable_silence.go)
- [api/v2/models/postable_silence.go](file://api/v2/models/postable_silence.go)
- [api/v2/models/silence.go](file://api/v2/models/silence.go)
- [api/v2/models/silence_status.go](file://api/v2/models/silence_status.go)
- [api/v2/models/matcher.go](file://api/v2/models/matcher.go)
- [api/v2/models/label_set.go](file://api/v2/models/label_set.go)
- [api/v2/restapi/operations/silence/get_silences.go](file://api/v2/restapi/operations/silence/get_silences.go)
- [api/v2/restapi/operations/silence/get_silences_parameters.go](file://api/v2/restapi/operations/silence/get_silences_parameters.go)
- [api/v2/restapi/operations/silence/post_silences.go](file://api/v2/restapi/operations/silence/post_silences.go)
- [api/v2/restapi/operations/silence/get_silence.go](file://api/v2/restapi/operations/silence/get_silence.go)
- [api/v2/restapi/operations/silence/get_silence_parameters.go](file://api/v2/restapi/operations/silence/get_silence_parameters.go)
- [api/v2/restapi/operations/silence/delete_silence.go](file://api/v2/restapi/operations/silence/delete_silence.go)
- [api/v2/restapi/operations/silence/delete_silence_parameters.go](file://api/v2/restapi/operations/silence/delete_silence_parameters.go)
- [silence/silence.go](file://silence/silence.go)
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
本文件为 Alertmanager 的静默 API 提供详尽的接口文档，覆盖以下端点与方法：
- GET /silences：列出静默，支持通过 filter 查询参数进行匹配过滤
- POST /silences：创建或更新静默
- GET /silence/{silenceID}：按 ID 获取静默详情
- DELETE /silence/{silenceID}：按 ID 删除静默

文档同时解释静默对象结构（gettableSilence 与 postableSilence 的差异）、静默状态（expired、active、pending）及其转换条件，并给出完整的请求/响应示例与最佳实践。

## 项目结构
静默 API 的实现由 OpenAPI 生成的模型层与路由处理器组成，核心位于 v2 API 层；业务逻辑由 silence 包提供。

```mermaid
graph TB
subgraph "API 路由层"
A["GET /silences<br/>处理器"] --> P1["参数解析<br/>filter 查询参数"]
B["POST /silences<br/>处理器"] --> P2["请求体解析<br/>postableSilence"]
C["GET /silence/{silenceID}<br/>处理器"] --> P3["路径参数解析<br/>UUID"]
D["DELETE /silence/{silenceID}<br/>处理器"] --> P3
end
subgraph "模型层"
M1["silence 模型"]
M2["matcher 模型"]
M3["labelSet 模型"]
M4["silenceStatus 模型"]
M5["gettableSilence 模型"]
M6["postableSilence 模型"]
end
subgraph "业务实现"
S["silence 包<br/>静默存储与状态机"]
end
A --> M5
B --> M6
C --> M5
D --> M5
M5 --> M1
M6 --> M1
M1 --> M2
M1 --> M3
M5 --> M4
A --> S
B --> S
C --> S
D --> S
```

图表来源
- [api/v2/restapi/operations/silence/get_silences.go:47-50](file://api/v2/restapi/operations/silence/get_silences.go#L47-L50)
- [api/v2/restapi/operations/silence/post_silences.go:49-52](file://api/v2/restapi/operations/silence/post_silences.go#L49-L52)
- [api/v2/restapi/operations/silence/get_silence.go:46-49](file://api/v2/restapi/operations/silence/get_silence.go#L46-L49)
- [api/v2/restapi/operations/silence/delete_silence.go:46-49](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L49)
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [silence/silence.go:321-336](file://silence/silence.go#L321-L336)

章节来源
- [api/v2/restapi/operations/silence/get_silences.go:47-50](file://api/v2/restapi/operations/silence/get_silences.go#L47-L50)
- [api/v2/restapi/operations/silence/post_silences.go:49-52](file://api/v2/restapi/operations/silence/post_silences.go#L49-L52)
- [api/v2/restapi/operations/silence/get_silence.go:46-49](file://api/v2/restapi/operations/silence/get_silence.go#L46-L49)
- [api/v2/restapi/operations/silence/delete_silence.go:46-49](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L49)

## 核心组件
- 静默模型（silence）
  - 字段：注释、创建者、开始/结束时间、匹配器、可选注解
  - 必填校验：注释、创建者、开始/结束时间、匹配器
- 匹配器（matcher）
  - 字段：名称、值、是否正则、是否等于
- 标签集合（labelSet）
  - 结构：字符串键值映射
- 静默状态（silenceStatus）
  - 枚举：expired、active、pending
- 可获取静默（gettableSilence）
  - 在静默模型基础上增加：唯一 ID、状态、最后更新时间
- 可提交静默（postableSilence）
  - 在静默模型基础上增加：可选 ID（用于更新）

章节来源
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)

## 架构总览
静默 API 的调用链路如下：客户端请求经由路由处理器绑定参数并校验，随后调用业务层（silence 包）完成查询、创建/更新、删除等操作，最终返回统一的模型结构。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Router as "路由处理器"
participant Model as "模型层"
participant Biz as "业务实现"
Client->>Router : "GET /silences?filter=..."
Router->>Model : "解析查询参数"
Router->>Biz : "执行查询"
Biz-->>Router : "返回静默列表"
Router-->>Client : "200 OK + 列表"
Client->>Router : "POST /silences {postableSilence}"
Router->>Model : "解析请求体"
Router->>Biz : "创建/更新静默"
Biz-->>Router : "返回新 ID"
Router-->>Client : "200 OK + {silenceID}"
Client->>Router : "GET /silence/{id}"
Router->>Model : "解析路径参数"
Router->>Biz : "按 ID 查询"
Biz-->>Router : "返回 gettableSilence"
Router-->>Client : "200 OK + 静默详情"
Client->>Router : "DELETE /silence/{id}"
Router->>Model : "解析路径参数"
Router->>Biz : "删除静默"
Biz-->>Router : "成功"
Router-->>Client : "204 No Content 或 200 OK"
```

图表来源
- [api/v2/restapi/operations/silence/get_silences.go:56-71](file://api/v2/restapi/operations/silence/get_silences.go#L56-L71)
- [api/v2/restapi/operations/silence/post_silences.go:59-74](file://api/v2/restapi/operations/silence/post_silences.go#L59-L74)
- [api/v2/restapi/operations/silence/get_silence.go:56-71](file://api/v2/restapi/operations/silence/get_silence.go#L56-L71)
- [api/v2/restapi/operations/silence/delete_silence.go:56-71](file://api/v2/restapi/operations/silence/delete_silence.go#L56-L71)
- [silence/silence.go:321-336](file://silence/silence.go#L321-L336)

## 详细组件分析

### GET /silences
- 功能：列出静默，支持通过 filter 查询参数进行匹配过滤
- 查询参数
  - filter：字符串数组，每个元素为一个匹配表达式，如 "alertname=MyAlert"，可重复传入以应用多个匹配器
- 返回
  - 成功：200 OK，返回静默数组（每项为 gettableSilence）
- 参数绑定与校验
  - 过滤表达式解析为数组，未提供时为空数组
- 示例
  - 请求：GET /silences?filter=alertname%3DMyAlert&filter=severity%3Dcritical
  - 响应：200 OK，数组中包含若干 gettableSilence

章节来源
- [api/v2/restapi/operations/silence/get_silences.go:47-50](file://api/v2/restapi/operations/silence/get_silences.go#L47-L50)
- [api/v2/restapi/operations/silence/get_silences_parameters.go:47-52](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L47-L52)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)

### POST /silences
- 功能：创建新的静默或更新现有静默
- 请求体
  - postableSilence：包含 silence 字段（注释、创建者、开始/结束时间、匹配器、可选注解），以及可选 ID（用于更新）
- 行为
  - 若请求体包含 ID，则尝试更新对应静默
  - 若不包含 ID，则创建新静默并返回新 ID
- 返回
  - 成功：200 OK，响应体包含新 ID（silenceID）
- 示例
  - 请求：POST /silences，Body 为 postableSilence
  - 响应：200 OK，Body：{"silenceID":"..."}
- 注意
  - 静默对象必须满足必填字段与格式校验（见“核心组件”）

章节来源
- [api/v2/restapi/operations/silence/post_silences.go:49-52](file://api/v2/restapi/operations/silence/post_silences.go#L49-L52)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)

### GET /silence/{silenceID}
- 功能：按 ID 获取单个静默详情
- 路径参数
  - silenceID：UUID
- 返回
  - 成功：200 OK，返回 gettableSilence
  - 未找到：404 Not Found
- 示例
  - 请求：GET /silence/{id}
  - 响应：200 OK，Body：gettableSilence

章节来源
- [api/v2/restapi/operations/silence/get_silence.go:46-49](file://api/v2/restapi/operations/silence/get_silence.go#L46-L49)
- [api/v2/restapi/operations/silence/get_silence_parameters.go:47-52](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L47-L52)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)

### DELETE /silence/{silenceID}
- 功能：按 ID 删除静默
- 路径参数
  - silenceID：UUID
- 返回
  - 成功：204 No Content 或 200 OK（视具体实现而定）
  - 未找到：404 Not Found
- 示例
  - 请求：DELETE /silence/{id}
  - 响应：204 No Content

章节来源
- [api/v2/restapi/operations/silence/delete_silence.go:46-49](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L49)
- [api/v2/restapi/operations/silence/delete_silence_parameters.go:47-52](file://api/v2/restapi/operations/silence/delete_silence_parameters.go#L47-L52)

### 静默对象结构说明
- gettableSilence
  - 字段：id（只读）、status（只读）、updatedAt（只读）、silence（见下）
  - 用途：对外返回的完整静默信息，包含状态与更新时间
- postableSilence
  - 字段：id（可选，用于更新）、silence
  - 用途：对外接收的静默创建/更新请求体
- silence（被组合）
  - 字段：comment（必填）、createdBy（必填）、startsAt（必填，日期时间）、endsAt（必填，日期时间）、matchers（必填）、annotations（可选）
  - 校验：必填字段均需满足格式要求；matchers 至少一组且非空；时间范围有效
- matcher
  - 字段：name（必填）、value（必填）、isRegex（必填）、isEqual（可选）
  - 用途：定义标签匹配规则
- labelSet
  - 结构：map[string]string，表示注解键值对
- silenceStatus
  - 字段：state（枚举：expired、active、pending）

```mermaid
classDiagram
class Silence {
+annotations
+comment
+createdBy
+endsAt
+matchers
+startsAt
}
class Matcher {
+isRegex
+name
+value
}
class LabelSet {
}
class SilenceStatus {
+state
}
class GettableSilence {
+id
+status
+updatedAt
}
class PostableSilence {
+id
}
GettableSilence --> Silence : "组合"
PostableSilence --> Silence : "组合"
Silence --> Matcher : "包含"
Silence --> LabelSet : "可选"
GettableSilence --> SilenceStatus : "包含"
```

图表来源
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)

章节来源
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)

### 静默状态与转换条件
- expired（已过期）
  - 条件：当前时间已超过 endsAt
- active（生效中）
  - 条件：当前时间处于 [startsAt, endsAt] 之间
- pending（等待生效）
  - 条件：当前时间早于 startsAt
- 状态转换
  - pending → active：到达 startsAt
  - active → expired：到达 endsAt
- 业务侧依据当前时间计算状态，API 返回当前状态

```mermaid
stateDiagram-v2
[*] --> pending
pending --> active : "到达 startsAt"
active --> expired : "到达 endsAt"
pending --> expired : "startsAt > now > endsAt"
```

图表来源
- [silence/silence.go:271-281](file://silence/silence.go#L271-L281)
- [api/v2/models/silence_status.go:69-79](file://api/v2/models/silence_status.go#L69-L79)

章节来源
- [silence/silence.go:271-281](file://silence/silence.go#L271-L281)
- [api/v2/models/silence_status.go:69-79](file://api/v2/models/silence_status.go#L69-L79)

### 静默在告警过滤中的工作机制与最佳实践
- 工作机制
  - 告警进入分发前，由静默器根据匹配器与当前时间判断是否抑制该告警
  - 缓存命中时快速判定；新增静默或版本变化时增量扫描匹配
- 最佳实践
  - 使用精确匹配器限定影响范围，避免误伤
  - 合理设置 startsAt/endsAt，确保静默窗口可控
  - 使用注释与创建者字段记录变更原因与责任人
  - 定期清理过期静默，保持状态一致性

章节来源
- [silence/silence.go:164-308](file://silence/silence.go#L164-L308)

## 依赖分析
- 路由到模型
  - GET /silences → get_silences_parameters → gettableSilence
  - POST /silences → postableSilence → silence
  - GET /silence/{id} → get_silence_parameters → gettableSilence
  - DELETE /silence/{id} → delete_silence_parameters → gettableSilence
- 模型间依赖
  - gettableSilence 组合 silence
  - postableSilence 组合 silence
  - silence 组合 matcher 与 labelSet
  - gettableSilence 组合 silenceStatus

```mermaid
graph LR
GS["get_silences_parameters"] --> GSI["gettableSilence"]
PS["post_silences"] --> PSI["postableSilence"]
GID["get_silence_parameters"] --> GSI
DID["delete_silence_parameters"] --> GSI
PSI --> S["silence"]
GSI --> S
S --> M["matcher"]
S --> L["labelSet"]
GSI --> SS["silenceStatus"]
```

图表来源
- [api/v2/restapi/operations/silence/get_silences_parameters.go:47-52](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L47-L52)
- [api/v2/restapi/operations/silence/get_silence_parameters.go](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L51)
- [api/v2/restapi/operations/silence/delete_silence_parameters.go](file://api/v2/restapi/operations/silence/delete_silence_parameters.go#L51)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)

章节来源
- [api/v2/restapi/operations/silence/get_silences_parameters.go:47-52](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L47-L52)
- [api/v2/restapi/operations/silence/get_silence_parameters.go](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L51)
- [api/v2/restapi/operations/silence/delete_silence_parameters.go](file://api/v2/restapi/operations/silence/delete_silence_parameters.go#L51)
- [api/v2/models/gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [api/v2/models/postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [api/v2/models/silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [api/v2/models/matcher.go:31-50](file://api/v2/models/matcher.go#L31-L50)
- [api/v2/models/label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [api/v2/models/silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)

## 性能考虑
- 查询优化
  - 版本索引支持增量扫描，减少全量扫描成本
  - 匹配器编译缓存提升匹配效率
- 写入与传播
  - 新增静默会递增版本号，便于增量同步
- 垃圾回收
  - 定期清理过期静默，释放内存与索引空间

章节来源
- [silence/silence.go:125-142](file://silence/silence.go#L125-L142)
- [silence/silence.go:330-336](file://silence/silence.go#L330-L336)
- [silence/silence.go:476-477](file://silence/silence.go#L476-L477)
- [silence/silence.go:638-700](file://silence/silence.go#L638-L700)

## 故障排查指南
- 常见错误与定位
  - 参数类型错误：路径参数 UUID 格式不正确
  - 查询参数无效：filter 数组解析失败
  - 请求体校验失败：silence 必填字段缺失或格式不合法
  - 静默不存在：按 ID 查询/删除返回 404
- 排查步骤
  - 检查请求路径与参数格式（UUID、日期时间）
  - 校验请求体字段完整性与匹配器合法性
  - 查看静默状态与时间窗口是否符合预期
  - 关注业务日志与指标（静默数量、查询耗时、GC 情况）

章节来源
- [api/v2/restapi/operations/silence/get_silence_parameters.go:98-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L98-L104)
- [api/v2/restapi/operations/silence/delete_silence_parameters.go:98-104](file://api/v2/restapi/operations/silence/delete_silence_parameters.go#L98-L104)
- [api/v2/restapi/operations/silence/get_silences_parameters.go:74-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L74-L94)
- [api/v2/models/silence.go:120-184](file://api/v2/models/silence.go#L120-L184)
- [silence/silence.go:638-700](file://silence/silence.go#L638-L700)

## 结论
静默 API 提供了完整的静默生命周期管理能力：创建/更新、查询、按 ID 获取与删除。通过清晰的模型设计与严格的参数校验，结合业务层的状态机与缓存机制，实现了高效稳定的告警抑制能力。建议在生产环境中遵循最小权限匹配、明确的时间窗口与完善的变更记录，以获得更好的可观测性与可维护性。

## 附录

### 请求/响应示例（文字版）
- 创建静默
  - 请求：POST /silences
  - Body（postableSilence）：包含 silence（comment、createdBy、startsAt、endsAt、matchers、annotations）
  - 响应：200 OK，Body：{"silenceID":"<新ID>"}
- 查询静默
  - 请求：GET /silences?filter=alertname%3DMyAlert&filter=severity%3Dcritical
  - 响应：200 OK，Body：数组，元素为 gettableSilence
- 按 ID 获取
  - 请求：GET /silence/{id}
  - 响应：200 OK，Body：gettableSilence
- 按 ID 删除
  - 请求：DELETE /silence/{id}
  - 响应：204 No Content 或 200 OK

章节来源
- [api/v2/restapi/operations/silence/post_silences.go:49-52](file://api/v2/restapi/operations/silence/post_silences.go#L49-L52)
- [api/v2/restapi/operations/silence/get_silences.go:47-50](file://api/v2/restapi/operations/silence/get_silences.go#L47-L50)
- [api/v2/restapi/operations/silence/get_silence.go:46-49](file://api/v2/restapi/operations/silence/get_silence.go#L46-L49)
- [api/v2/restapi/operations/silence/delete_silence.go:46-49](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L49)