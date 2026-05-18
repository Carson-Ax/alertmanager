# 接收器 API

<cite>
**本文引用的文件**
- [api/v2/restapi/operations/receiver/get_receivers.go](file://api/v2/restapi/operations/receiver/get_receivers.go)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go](file://api/v2/restapi/operations/receiver/get_receivers_responses.go)
- [api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go](file://api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go)
- [api/v2/models/receiver.go](file://api/v2/models/receiver.go)
- [api/v2/client/receiver/get_receivers_parameters.go](file://api/v2/client/receiver/get_receivers_parameters.go)
- [api/v2/client/receiver/get_receivers_responses.go](file://api/v2/client/receiver/get_receivers_responses.go)
- [api/v2/restapi/configure_alertmanager.go](file://api/v2/restapi/configure_alertmanager.go)
- [config/receiver/receiver.go](file://config/receiver/receiver.go)
- [config/testdata/conf.good.yml](file://config/testdata/conf.good.yml)
- [dispatch/route.go](file://dispatch/route.go)
- [dispatch/route_test.go](file://dispatch/route_test.go)
- [ui/app/src/Data/Receiver.elm](file://ui/app/src/Data/Receiver.elm)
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
本文件为 Alertmanager 的接收器 API 提供完整、可操作的文档，重点覆盖 /receivers 端点：获取所有通知接收器（通知集成）的名称列表。内容包括：
- 接收器的概念与在告警路由中的作用
- /receivers 端点的请求/响应规范与数据结构
- 返回的接收器名称列表格式与结构
- 接收器与配置文件中接收器定义的关系
- 实际调用示例与最佳实践
- 如何通过该 API 验证配置正确性

## 项目结构
围绕 /receivers 端点的相关代码分布在以下模块：
- OpenAPI/Swagger 操作与路由：api/v2/restapi/operations/receiver
- 响应模型与客户端生成：api/v2/models、api/v2/client/receiver
- API 服务端配置与处理器占位：api/v2/restapi/configure_alertmanager.go
- 配置解析与接收器构建：config/receiver/receiver.go
- 路由匹配与接收器关联：dispatch/route.go
- 示例配置：config/testdata/conf.good.yml
- UI 类型定义（便于理解数据结构）：ui/app/src/Data/Receiver.elm

```mermaid
graph TB
subgraph "API 层"
A["get_receivers.go<br/>路由与处理器绑定"]
B["get_receivers_responses.go<br/>200 响应类型"]
C["get_receivers_urlbuilder.go<br/>URL 构造"]
end
subgraph "模型与客户端"
D["models/receiver.go<br/>Receiver 结构体"]
E["client/receiver/*<br/>参数/响应客户端"]
end
subgraph "配置与运行时"
F["configure_alertmanager.go<br/>API 注册与处理器占位"]
G["config/receiver/receiver.go<br/>接收器集成构建"]
H["dispatch/route.go<br/>路由匹配逻辑"]
end
A --> B
A --> C
B --> D
E --> D
F --> A
G --> H
```

图表来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-71](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L71)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go:33-76](file://api/v2/restapi/operations/receiver/get_receivers_responses.go#L33-L76)
- [api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go:28-61](file://api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go#L28-L61)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)
- [dispatch/route.go:41-60](file://dispatch/route.go#L41-L60)

章节来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-71](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L71)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go:33-76](file://api/v2/restapi/operations/receiver/get_receivers_responses.go#L33-L76)
- [api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go:28-61](file://api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go#L28-L61)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)
- [dispatch/route.go:41-60](file://dispatch/route.go#L41-L60)

## 核心组件
- /receivers 端点
  - 方法与路径：GET /receivers
  - 功能：返回当前配置中所有接收器的名称列表
  - 响应：200 OK，返回数组，元素为包含 name 字段的对象
- 数据模型
  - Receiver：仅包含 name 字段（字符串），必填
- 客户端与参数
  - 参数对象支持超时、上下文、自定义 HTTP 客户端等
  - 成功响应类型为 GetReceiversOK，负载为 []*models.Receiver
- 服务端配置
  - 在 configure_alertmanager.go 中注册了接收器 API 的处理器占位（尚未实现具体逻辑）

章节来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-50](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L50)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)

## 架构总览
下图展示了从客户端到服务端再到配置层的整体流程。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant API as "API 路由<br/>get_receivers.go"
participant Handler as "处理器占位<br/>configure_alertmanager.go"
participant Model as "模型<br/>receiver.go"
participant Config as "配置/接收器构建<br/>config/receiver/receiver.go"
Client->>API : "GET /receivers"
API->>Handler : "调用处理器占位"
Handler-->>API : "返回占位响应当前未实现"
API-->>Client : "200 OK 或错误"
Note over Client,Config : "接收器名称来源于配置文件中的 receivers 列表"
```

图表来源
- [api/v2/restapi/operations/receiver/get_receivers.go:56-70](file://api/v2/restapi/operations/receiver/get_receivers.go#L56-L70)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)

## 详细组件分析

### /receivers 端点与数据模型
- 端点定义
  - 路由注释明确：获取所有接收器（通知集成）名称列表
  - URL 构造默认基础路径为 /api/v2/，最终路径为 /receivers
- 响应模型
  - Receiver：包含 name 字段（字符串，必填）
  - 客户端与服务端均以数组形式返回多个接收器
- 客户端参数
  - 支持设置超时、上下文、自定义 HTTP 客户端
  - 参数写入请求时会应用超时设置

```mermaid
classDiagram
class Receiver {
+string name
}
class GetReceiversOK {
+[]*Receiver Payload
+WriteResponse(rw, producer)
}
class GetReceiversParams {
+timeout
+Context
+HTTPClient
+WriteToRequest(r,c)
}
GetReceiversOK --> Receiver : "包含"
GetReceiversParams --> GetReceiversOK : "生成响应"
```

图表来源
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go:33-76](file://api/v2/restapi/operations/receiver/get_receivers_responses.go#L33-L76)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)

章节来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-50](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L50)
- [api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go:28-61](file://api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go#L28-L61)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)

### 接收器与配置文件的关系
- 配置文件中的 receivers 数组定义了可用的接收器名称
- 接收器名称用于路由配置中的 receiver 字段，决定告警最终发送到哪个接收器
- 接收器集成（如 email、slack、pagerduty 等）由配置解析后构建，但 /receivers 仅返回名称列表

```mermaid
flowchart TD
Start(["读取配置文件"]) --> Parse["解析 receivers 列表"]
Parse --> Names["提取接收器名称数组"]
Names --> RouteBind["在路由中引用接收器名称"]
RouteBind --> Dispatch["告警分发到对应接收器"]
Names --> API["/receivers 返回名称列表"]
```

图表来源
- [config/testdata/conf.good.yml:85-118](file://config/testdata/conf.good.yml#L85-L118)
- [dispatch/route.go:75-77](file://dispatch/route.go#L75-L77)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)

章节来源
- [config/testdata/conf.good.yml:85-118](file://config/testdata/conf.good.yml#L85-L118)
- [dispatch/route.go:75-77](file://dispatch/route.go#L75-L77)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)

### 接收器在告警路由匹配中的重要性
- 路由树根据标签匹配规则选择匹配的接收器
- 匹配结果决定了告警是否进入某个子路由以及最终发送到哪个接收器
- 接收器名称必须与配置文件中的 receivers.name 对应，否则路由无法解析

```mermaid
flowchart TD
A["收到告警标签集"] --> B["按路由树深度优先匹配"]
B --> C{"是否匹配当前节点"}
C --> |否| D["返回空匹配"]
C --> |是| E["遍历子路由"]
E --> F{"是否命中子路由"}
F --> |是且不继续| G["使用该子路由接收器"]
F --> |是且继续| H["继续匹配下一个兄弟节点"]
F --> |否| I["使用当前节点接收器"]
```

图表来源
- [dispatch/route.go:158-183](file://dispatch/route.go#L158-L183)
- [dispatch/route_test.go:252-270](file://dispatch/route_test.go#L252-L270)

章节来源
- [dispatch/route.go:158-183](file://dispatch/route.go#L158-L183)
- [dispatch/route_test.go:252-270](file://dispatch/route_test.go#L252-L270)

### API 调用示例与使用方式
- 请求
  - 方法：GET
  - 路径：/api/v2/receivers
  - 成功状态码：200
- 响应
  - 类型：[]*Receiver
  - 元素字段：name（字符串）
- 使用场景
  - 在 UI 或自动化工具中列出可用接收器，以便用户选择或校验配置
  - 与路由配置联动，确保路由引用的接收器名称存在于列表中

章节来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-50](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L50)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go:33-76](file://api/v2/restapi/operations/receiver/get_receivers_responses.go#L33-L76)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)

### 最佳实践与常见配置示例
- 接收器命名规范
  - 使用语义化名称，避免特殊字符，保持唯一性
  - 与团队职责或服务模块一一对应
- 路由引用一致性
  - 路由中的 receiver 必须与 receivers.name 完全一致
- 配置验证建议
  - 通过 /receivers 获取名称列表并与路由配置对比
  - 使用配置检查工具验证 YAML 语法与字段完整性
- 常见配置示例参考
  - 示例配置文件中定义了多个接收器（如 team-X-mails、team-X-pager 等），可作为命名与结构的参考

章节来源
- [config/testdata/conf.good.yml:85-118](file://config/testdata/conf.good.yml#L85-L118)

## 依赖分析
- 组件耦合
  - /receivers 端点依赖 OpenAPI 路由与响应模型
  - 客户端依赖模型与 URL 构造器
  - 服务端处理器占位位于 configure_alertmanager.go
- 外部依赖
  - 配置解析与接收器集成构建来自 config/receiver/receiver.go
  - 路由匹配逻辑来自 dispatch/route.go

```mermaid
graph LR
R["get_receivers.go"] --> M["models/receiver.go"]
R --> U["get_receivers_urlbuilder.go"]
R --> O["get_receivers_responses.go"]
C["configure_alertmanager.go"] --> R
P["client/receiver/*"] --> M
CFG["config/receiver/receiver.go"] --> RT["dispatch/route.go"]
```

图表来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-71](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L71)
- [api/v2/models/receiver.go:31-39](file://api/v2/models/receiver.go#L31-L39)
- [api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go:28-61](file://api/v2/restapi/operations/receiver/get_receivers_urlbuilder.go#L28-L61)
- [api/v2/restapi/operations/receiver/get_receivers_responses.go:33-76](file://api/v2/restapi/operations/receiver/get_receivers_responses.go#L33-L76)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [api/v2/client/receiver/get_receivers_parameters.go:33-80](file://api/v2/client/receiver/get_receivers_parameters.go#L33-L80)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)
- [dispatch/route.go:41-60](file://dispatch/route.go#L41-L60)

章节来源
- [api/v2/restapi/operations/receiver/get_receivers.go:46-71](file://api/v2/restapi/operations/receiver/get_receivers.go#L46-L71)
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [config/receiver/receiver.go:46-122](file://config/receiver/receiver.go#L46-L122)
- [dispatch/route.go:41-60](file://dispatch/route.go#L41-L60)

## 性能考虑
- /receivers 是只读查询，通常开销极小
- 建议在 UI 或工具中缓存接收器列表，减少重复请求
- 若配置频繁变更，建议在变更后重新拉取列表并进行一致性校验

## 故障排查指南
- 404/未找到
  - 确认服务端已启用 v2 API，并正确加载 OpenAPI 规范
- 501 未实现
  - 当前服务端处理器占位尚未实现具体逻辑，需等待后续版本或自行扩展
- 返回为空数组
  - 检查配置文件是否包含 receivers 列表
  - 确认配置已生效（可通过其他接口验证配置状态）
- 名称不一致导致路由异常
  - 使用 /receivers 校验接收器名称，确保与路由配置一致

章节来源
- [api/v2/restapi/configure_alertmanager.go:81-87](file://api/v2/restapi/configure_alertmanager.go#L81-L87)
- [api/v2/client/receiver/get_receivers_responses.go:34-65](file://api/v2/client/receiver/get_receivers_responses.go#L34-L65)

## 结论
/receivers 端点为用户提供了一个简单而关键的能力：获取当前配置中所有可用接收器的名称列表。它与配置文件中的 receivers 定义紧密相关，并直接影响路由匹配与告警分发。尽管当前服务端处理器占位尚未实现，但其数据模型与客户端接口已经完备，便于在后续版本中快速落地。建议在日常运维中结合该 API 进行配置校验与一致性检查，确保告警路由的正确性与可维护性。

## 附录
- 数据模型参考（UI 类型定义）
  - Receiver 类型包含 name 字段，便于前端渲染与交互

章节来源
- [ui/app/src/Data/Receiver.elm:21-23](file://ui/app/src/Data/Receiver.elm#L21-L23)