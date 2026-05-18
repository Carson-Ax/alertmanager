# 静默 API 操作

<cite>
**本文引用的文件**
- [post_silences.go](file://api/v2/restapi/operations/silence/post_silences.go)
- [get_silences.go](file://api/v2/restapi/operations/silence/get_silences.go)
- [get_silence.go](file://api/v2/restapi/operations/silence/get_silence.go)
- [delete_silence.go](file://api/v2/restapi/operations/silence/delete_silence.go)
- [get_silences_parameters.go](file://api/v2/restapi/operations/silence/get_silences_parameters.go)
- [post_silences_parameters.go](file://api/v2/restapi/operations/silence/post_silences_parameters.go)
- [get_silence_parameters.go](file://api/v2/restapi/operations/silence/get_silence_parameters.go)
- [silence.go](file://api/v2/models/silence.go)
- [gettable_silence.go](file://api/v2/models/gettable_silence.go)
- [postable_silence.go](file://api/v2/models/postable_silence.go)
- [silence_status.go](file://api/v2/models/silence_status.go)
- [label_set.go](file://api/v2/models/label_set.go)
- [silence_client.go](file://api/v2/client/silence/silence_client.go)
- [configure_alertmanager.go](file://api/v2/restapi/configure_alertmanager.go)
- [openapi.yaml](file://api/v2/openapi.yaml)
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
本文件系统性梳理 AlertManager v2 静默（Silence）相关的 REST API，覆盖创建、查询、更新与删除等操作。文档基于仓库中自动生成的 OpenAPI 客户端与服务端路由、模型定义，结合参数绑定与验证逻辑，给出接口规范、请求/响应格式、错误处理、过滤与排序、分页机制说明，并提供客户端集成与性能优化建议。

## 项目结构
静默 API 的核心由以下层次构成：
- 路由层：各 HTTP 动作对应的路由处理器，负责参数绑定与响应返回。
- 参数绑定层：解析查询参数或请求体，进行类型转换与校验。
- 模型层：定义静默实体、可写入模型、可读取模型及状态枚举。
- 客户端层：OpenAPI 自动生成的静默 API 客户端，封装 HTTP 请求与读取器。
- 服务端配置：注册各静默操作的处理器函数（当前默认为未实现占位）。

```mermaid
graph TB
subgraph "路由层"
PS["POST /silences<br/>post_silences.go"]
GS["GET /silences<br/>get_silences.go"]
GSPEC["GET /silence/{silenceID}<br/>get_silence.go"]
DS["DELETE /silence/{silenceID}<br/>delete_silence.go"]
end
subgraph "参数绑定层"
PBP["post_silences_parameters.go"]
GBP["get_silences_parameters.go"]
GSP["get_silence_parameters.go"]
end
subgraph "模型层"
SModel["silence.go"]
GSModel["gettable_silence.go"]
PSModel["postable_silence.go"]
SStatus["silence_status.go"]
LSet["label_set.go"]
end
subgraph "客户端层"
SCli["silence_client.go"]
end
subgraph "服务端配置"
Cfg["configure_alertmanager.go"]
end
PS --> PBP
GS --> GBP
GSPEC --> GSP
DS --> GSP
PBP --> PSModel
GBP --> SModel
GSP --> SModel
PSModel --> SModel
SModel --> SStatus
SModel --> LSet
SCli --> PS
SCli --> GS
SCli --> GSPEC
SCli --> DS
Cfg --> PS
Cfg --> GS
Cfg --> GSPEC
Cfg --> DS
```

**图表来源**
- [post_silences.go:49-74](file://api/v2/restapi/operations/silence/post_silences.go#L49-L74)
- [get_silences.go:46-71](file://api/v2/restapi/operations/silence/get_silences.go#L46-L71)
- [get_silence.go:46-71](file://api/v2/restapi/operations/silence/get_silence.go#L46-L71)
- [delete_silence.go:46-71](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L71)
- [post_silences_parameters.go:35-100](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L35-L100)
- [get_silences_parameters.go:31-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L31-L94)
- [get_silence_parameters.go:31-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L31-L104)
- [silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [silence_client.go:60-260](file://api/v2/client/silence/silence_client.go#L60-L260)
- [configure_alertmanager.go:42-129](file://api/v2/restapi/configure_alertmanager.go#L42-L129)

**章节来源**
- [post_silences.go:1-112](file://api/v2/restapi/operations/silence/post_silences.go#L1-L112)
- [get_silences.go:1-72](file://api/v2/restapi/operations/silence/get_silences.go#L1-L72)
- [get_silence.go:1-72](file://api/v2/restapi/operations/silence/get_silence.go#L1-L72)
- [delete_silence.go:1-72](file://api/v2/restapi/operations/silence/delete_silence.go#L1-L72)
- [post_silences_parameters.go:1-101](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L1-L101)
- [get_silences_parameters.go:1-95](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L1-L95)
- [get_silence_parameters.go:1-105](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L1-L105)
- [silence.go:1-261](file://api/v2/models/silence.go#L1-L261)
- [gettable_silence.go:1-245](file://api/v2/models/gettable_silence.go#L1-L245)
- [postable_silence.go:1-134](file://api/v2/models/postable_silence.go#L1-L134)
- [silence_status.go:1-125](file://api/v2/models/silence_status.go#L1-L125)
- [label_set.go:1-42](file://api/v2/models/label_set.go#L1-L42)
- [silence_client.go:1-260](file://api/v2/client/silence/silence_client.go#L1-L260)
- [configure_alertmanager.go:1-158](file://api/v2/restapi/configure_alertmanager.go#L1-L158)

## 核心组件
- 静默模型（Silence）：包含注释、创建人、开始/结束时间、匹配器与可选注解标签集。
- 可写入模型（PostableSilence）：在静默模型基础上允许携带可选 ID 字段，用于创建或更新。
- 可读取模型（GettableSilence）：在静默模型基础上增加只读字段（如 ID、状态、更新时间）。
- 静默状态（SilenceStatus）：枚举值包括 expired、active、pending。
- 标签集合（LabelSet）：键值对映射，用于注解。
- 路由与处理器：提供 POST /silences、GET /silences、GET /silence/{id}、DELETE /silence/{id} 四个端点。
- 参数绑定：查询参数 filter 支持多值；路径参数 silenceID 为 UUID；请求体为 PostableSilence。
- 客户端：OpenAPI 自动生成的 Go 客户端，支持基础认证与 Bearer Token。

**章节来源**
- [silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)
- [post_silences.go:49-74](file://api/v2/restapi/operations/silence/post_silences.go#L49-L74)
- [get_silences.go:46-71](file://api/v2/restapi/operations/silence/get_silences.go#L46-L71)
- [get_silence.go:46-71](file://api/v2/restapi/operations/silence/get_silence.go#L46-L71)
- [delete_silence.go:46-71](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L71)
- [silence_client.go:60-260](file://api/v2/client/silence/silence_client.go#L60-L260)

## 架构总览
下图展示静默 API 的端到端调用链：客户端发起 HTTP 请求，路由层绑定参数，模型层执行验证，最终由服务端处理器返回响应。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Route as "路由处理器"
participant Bind as "参数绑定"
participant Model as "模型验证"
participant Handler as "处理器(待实现)"
participant Resp as "响应"
Client->>Route : "HTTP 请求"
Route->>Bind : "绑定查询/路径/请求体"
Bind->>Model : "校验类型与格式"
Model-->>Route : "通过/失败"
Route->>Handler : "调用处理器"
Handler-->>Resp : "返回响应体/错误"
Resp-->>Client : "HTTP 响应"
```

**图表来源**
- [post_silences.go:59-74](file://api/v2/restapi/operations/silence/post_silences.go#L59-L74)
- [get_silences.go:56-71](file://api/v2/restapi/operations/silence/get_silences.go#L56-L71)
- [get_silence.go:56-71](file://api/v2/restapi/operations/silence/get_silence.go#L56-L71)
- [delete_silence.go:56-71](file://api/v2/restapi/operations/silence/delete_silence.go#L56-L71)
- [post_silences_parameters.go:62-100](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L62-L100)
- [get_silences_parameters.go:58-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L58-L94)
- [get_silence_parameters.go:58-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L58-L104)
- [configure_alertmanager.go:60-122](file://api/v2/restapi/configure_alertmanager.go#L60-L122)

## 详细组件分析

### POST /silences 创建静默
- 方法与路径：POST /silences
- 请求体：PostableSilence（包含 comment、createdBy、startsAt、endsAt、matchers、可选 annotations）
- 成功响应：返回包含 silenceID 的对象
- 错误处理：参数绑定失败或模型校验失败时返回相应错误；当前服务端处理器为未实现占位

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "PostSilences 路由"
participant B as "参数绑定"
participant M as "模型校验"
participant H as "处理器(待实现)"
participant O as "响应"
C->>R : "POST /silences (JSON)"
R->>B : "BindValidRequest"
B->>M : "校验 PostableSilence"
M-->>B : "通过/失败"
B-->>R : "参数对象"
R->>H : "Handle(params)"
H-->>O : "返回 PostSilencesOKBody"
O-->>C : "200 OK + silenceID"
```

**图表来源**
- [post_silences.go:49-74](file://api/v2/restapi/operations/silence/post_silences.go#L49-L74)
- [post_silences_parameters.go:35-100](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L35-L100)
- [postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [configure_alertmanager.go:116-122](file://api/v2/restapi/configure_alertmanager.go#L116-L122)

**章节来源**
- [post_silences.go:49-112](file://api/v2/restapi/operations/silence/post_silences.go#L49-L112)
- [post_silences_parameters.go:35-101](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L35-L101)
- [postable_silence.go:30-134](file://api/v2/models/postable_silence.go#L30-L134)
- [silence.go:32-261](file://api/v2/models/silence.go#L32-L261)
- [configure_alertmanager.go:116-122](file://api/v2/restapi/configure_alertmanager.go#L116-L122)

### GET /silences 查询静默列表
- 方法与路径：GET /silences
- 查询参数：
  - filter：字符串数组，支持多值，用于按标签匹配过滤
- 成功响应：静默列表（GettableSilence 数组），每项包含 id、status、updated_at 与静默主体
- 错误处理：参数绑定失败或格式不合法时返回错误；当前服务端处理器为未实现占位

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "GetSilences 路由"
participant B as "参数绑定"
participant H as "处理器(待实现)"
participant O as "响应"
C->>R : "GET /silences?filter=...&filter=..."
R->>B : "BindValidRequest"
B-->>R : "GetSilencesParams(Filter[])"
R->>H : "Handle(params)"
H-->>O : "返回静默列表"
O-->>C : "200 OK + 列表"
```

**图表来源**
- [get_silences.go:46-71](file://api/v2/restapi/operations/silence/get_silences.go#L46-L71)
- [get_silences_parameters.go:39-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L39-L94)
- [gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [configure_alertmanager.go:95-101](file://api/v2/restapi/configure_alertmanager.go#L95-L101)

**章节来源**
- [get_silences.go:46-72](file://api/v2/restapi/operations/silence/get_silences.go#L46-L72)
- [get_silences_parameters.go:39-95](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L39-L95)
- [gettable_silence.go:32-245](file://api/v2/models/gettable_silence.go#L32-L245)
- [configure_alertmanager.go:95-101](file://api/v2/restapi/configure_alertmanager.go#L95-L101)

### GET /silence/{silenceID} 获取单个静默
- 方法与路径：GET /silence/{silenceID}
- 路径参数：
  - silenceID：UUID 类型，必填
- 成功响应：GettableSilence 对象
- 错误处理：UUID 格式不合法或处理器未实现时返回错误

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "GetSilence 路由"
participant B as "参数绑定"
participant H as "处理器(待实现)"
participant O as "响应"
C->>R : "GET /silence/{silenceID}"
R->>B : "BindValidRequest"
B-->>R : "GetSilenceParams(SilenceID)"
R->>H : "Handle(params)"
H-->>O : "返回 GettableSilence"
O-->>C : "200 OK"
```

**图表来源**
- [get_silence.go:46-71](file://api/v2/restapi/operations/silence/get_silence.go#L46-L71)
- [get_silence_parameters.go:39-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L39-L104)
- [gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [configure_alertmanager.go:88-94](file://api/v2/restapi/configure_alertmanager.go#L88-L94)

**章节来源**
- [get_silence.go:46-72](file://api/v2/restapi/operations/silence/get_silence.go#L46-L72)
- [get_silence_parameters.go:39-105](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L39-L105)
- [gettable_silence.go:32-245](file://api/v2/models/gettable_silence.go#L32-L245)
- [configure_alertmanager.go:88-94](file://api/v2/restapi/configure_alertmanager.go#L88-L94)

### DELETE /silence/{silenceID} 删除静默
- 方法与路径：DELETE /silence/{silenceID}
- 路径参数：
  - silenceID：UUID 类型，必填
- 成功响应：无内容（204/200 视具体实现）
- 错误处理：UUID 格式不合法或处理器未实现时返回错误

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "DeleteSilence 路由"
participant B as "参数绑定"
participant H as "处理器(待实现)"
participant O as "响应"
C->>R : "DELETE /silence/{silenceID}"
R->>B : "BindValidRequest"
B-->>R : "GetSilenceParams(SilenceID)"
R->>H : "Handle(params)"
H-->>O : "返回成功/错误"
O-->>C : "200/204 或错误"
```

**图表来源**
- [delete_silence.go:46-71](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L71)
- [get_silence_parameters.go:73-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L73-L104)
- [configure_alertmanager.go:60-66](file://api/v2/restapi/configure_alertmanager.go#L60-L66)

**章节来源**
- [delete_silence.go:46-72](file://api/v2/restapi/operations/silence/delete_silence.go#L46-L72)
- [get_silence_parameters.go:73-105](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L73-L105)
- [configure_alertmanager.go:60-66](file://api/v2/restapi/configure_alertmanager.go#L60-L66)

### 数据模型与验证
- 静默模型（Silence）：必填字段 comment、createdBy、startsAt、endsAt、matchers；可选 annotations；字段格式为日期时间；matchers 与 annotations 需进一步验证。
- 可写入模型（PostableSilence）：继承静默模型，允许携带可选 id。
- 可读取模型（GettableSilence）：继承静默模型，新增 id、status、updated_at。
- 静默状态（SilenceStatus）：枚举值为 expired、active、pending。
- 标签集合（LabelSet）：字符串到字符串的映射。

```mermaid
classDiagram
class Silence {
+注释 : string
+创建人 : string
+开始时间 : datetime
+结束时间 : datetime
+匹配器 : Matchers
+注解 : LabelSet?
}
class PostableSilence {
+ID : string?
+继承 : Silence
}
class GettableSilence {
+ID : string
+状态 : SilenceStatus
+更新时间 : datetime
+继承 : Silence
}
class SilenceStatus {
+状态 : enum(expired|active|pending)
}
class LabelSet {
+映射 : map[string]string
}
PostableSilence --> Silence : "继承"
GettableSilence --> Silence : "继承"
Silence --> SilenceStatus : "使用"
Silence --> LabelSet : "使用"
```

**图表来源**
- [silence.go:32-61](file://api/v2/models/silence.go#L32-L61)
- [postable_silence.go:30-39](file://api/v2/models/postable_silence.go#L30-L39)
- [gettable_silence.go:32-51](file://api/v2/models/gettable_silence.go#L32-L51)
- [silence_status.go:32-41](file://api/v2/models/silence_status.go#L32-L41)
- [label_set.go:28-31](file://api/v2/models/label_set.go#L28-L31)

**章节来源**
- [silence.go:32-261](file://api/v2/models/silence.go#L32-L261)
- [postable_silence.go:30-134](file://api/v2/models/postable_silence.go#L30-L134)
- [gettable_silence.go:32-245](file://api/v2/models/gettable_silence.go#L32-L245)
- [silence_status.go:32-125](file://api/v2/models/silence_status.go#L32-L125)
- [label_set.go:28-42](file://api/v2/models/label_set.go#L28-L42)

### 过滤、排序与分页
- 过滤：GET /silences 支持 filter 查询参数，可重复传入以应用多个匹配条件。
- 排序：未在当前路由定义中发现显式排序参数。
- 分页：未在当前路由定义中发现分页参数（如 limit/offset 或 cursor）。

**章节来源**
- [get_silences_parameters.go:47-52](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L47-L52)
- [get_silences.go:46-71](file://api/v2/restapi/operations/silence/get_silences.go#L46-L71)

### 客户端集成
- 客户端生成：基于 OpenAPI 规范生成的 Go 客户端，支持基本认证与 Bearer Token。
- 主要方法：
  - DeleteSilence(params)
  - GetSilence(params)
  - GetSilences(params)
  - PostSilences(params)
- 认证方式：
  - NewClientWithBasicAuth(host, basePath, scheme, user, password)
  - NewClientWithBearerToken(host, basePath, scheme, bearerToken)

```mermaid
classDiagram
class Client {
+DeleteSilence(params) *DeleteSilenceOK,error
+GetSilence(params) *GetSilenceOK,error
+GetSilences(params) *GetSilencesOK,error
+PostSilences(params) *PostSilencesOK,error
+SetTransport(transport)
}
class Transport {
+Submit(operation) (interface{}, error)
}
Client --> Transport : "使用"
```

**图表来源**
- [silence_client.go:60-260](file://api/v2/client/silence/silence_client.go#L60-L260)

**章节来源**
- [silence_client.go:30-260](file://api/v2/client/silence/silence_client.go#L30-L260)

## 依赖分析
- 路由与处理器：各路由处理器依赖参数绑定层与模型层；服务端配置文件注册处理器函数（当前为未实现占位）。
- 参数绑定：查询参数 filter 解析为字符串数组；路径参数 silenceID 绑定为 UUID 并校验格式。
- 模型验证：请求体 PostableSilence 与静默模型均包含严格的字段与格式校验。
- 客户端：统一通过 ClientTransport 提交请求，Reader 负责响应读取。

```mermaid
graph LR
Route["路由处理器"] --> Bind["参数绑定"]
Bind --> Model["模型验证"]
Model --> Handler["处理器(待实现)"]
Client["客户端"] --> Transport["传输层"]
Transport --> Route
```

**图表来源**
- [post_silences.go:59-74](file://api/v2/restapi/operations/silence/post_silences.go#L59-L74)
- [get_silences.go:56-71](file://api/v2/restapi/operations/silence/get_silences.go#L56-L71)
- [get_silence.go:56-71](file://api/v2/restapi/operations/silence/get_silence.go#L56-L71)
- [delete_silence.go:56-71](file://api/v2/restapi/operations/silence/delete_silence.go#L56-L71)
- [post_silences_parameters.go:62-100](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L62-L100)
- [get_silences_parameters.go:58-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L58-L94)
- [get_silence_parameters.go:58-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L58-L104)
- [silence_client.go:87-254](file://api/v2/client/silence/silence_client.go#L87-L254)
- [configure_alertmanager.go:60-122](file://api/v2/restapi/configure_alertmanager.go#L60-L122)

**章节来源**
- [configure_alertmanager.go:60-122](file://api/v2/restapi/configure_alertmanager.go#L60-L122)
- [silence_client.go:87-254](file://api/v2/client/silence/silence_client.go#L87-L254)

## 性能考虑
- 模型校验开销：请求体与参数均进行严格校验，建议在客户端尽早构造符合规范的数据，减少无效请求。
- 批量查询：GET /silences 支持多 filter 条件，建议合并为最少的请求次数，避免过多网络往返。
- 缓存策略：客户端可在短期内缓存查询结果（注意静默状态变化），降低重复请求。
- 并发控制：客户端并发调用时建议限制最大并发数，避免对服务端造成瞬时压力。
- 传输优化：优先使用 HTTPS 与长连接，减少握手开销。

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- 参数绑定错误：检查查询参数 filter 是否正确传递；路径参数 silenceID 是否为合法 UUID。
- 模型校验失败：确认请求体字段完整且格式正确（如 startsAt/endsAt 为日期时间格式，matchers 合法）。
- 处理器未实现：当前服务端配置中静默相关处理器均为未实现占位，需在生产环境替换为实际实现。
- 客户端异常：检查认证信息（Basic/Bearer）是否正确；确认主机、路径与协议配置一致。

**章节来源**
- [post_silences_parameters.go:62-100](file://api/v2/restapi/operations/silence/post_silences_parameters.go#L62-L100)
- [get_silences_parameters.go:58-94](file://api/v2/restapi/operations/silence/get_silences_parameters.go#L58-L94)
- [get_silence_parameters.go:58-104](file://api/v2/restapi/operations/silence/get_silence_parameters.go#L58-L104)
- [silence.go:63-184](file://api/v2/models/silence.go#L63-L184)
- [configure_alertmanager.go:60-122](file://api/v2/restapi/configure_alertmanager.go#L60-L122)

## 结论
静默 API 在当前仓库中已具备完整的 OpenAPI 定义、参数绑定与模型校验，以及自动生成的客户端。四个核心端点（创建、查询列表、查询单个、删除）均已就绪，但服务端处理器目前为占位实现。建议在生产环境中：
- 实现静默处理器逻辑，确保幂等性与一致性；
- 明确排序与分页策略，提升查询效率；
- 强化限流与配额管理，保障系统稳定性；
- 在客户端侧做好重试、退避与错误分类处理。

[本节为总结性内容，无需特定文件引用]

## 附录
- OpenAPI 规范：可通过 openapi.yaml 查看完整契约定义。
- 客户端初始化：支持 Basic Auth 与 Bearer Token 两种认证方式。

**章节来源**
- [openapi.yaml](file://api/v2/openapi.yaml)
- [silence_client.go:35-58](file://api/v2/client/silence/silence_client.go#L35-L58)