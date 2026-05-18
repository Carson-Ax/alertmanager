# Jira 集成

<cite>
**本文引用的文件**
- [notify/jira/jira.go](file://notify/jira/jira.go)
- [notify/jira/types.go](file://notify/jira/types.go)
- [notify/jira/jira_test.go](file://notify/jira/jira_test.go)
- [config/notifiers.go](file://config/notifiers.go)
- [config/receiver/receiver.go](file://config/receiver/receiver.go)
- [notify/util.go](file://notify/util.go)
- [template/default.tmpl](file://template/default.tmpl)
- [docs/configuration.md](file://docs/configuration.md)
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
本文件面向需要在 AlertManager 中集成 Jira 事件管理平台的工程团队，系统性说明如何通过 Jira API 完成告警到问题（Issue）的创建、更新与关闭，并覆盖以下关键主题：
- Jira API 集成配置：支持 Jira Cloud（REST API v3）与 Jira Data Center（REST API v2），自动识别与路径适配
- 认证方式：通过 HTTP 客户端配置传递个人访问令牌（PAT），Cloud 使用基础认证（邮箱+PAT），DC 使用 Authorization 头
- 问题生命周期：搜索现有问题、创建新问题、按需更新摘要/描述、根据状态执行“重新开启/关闭”工作流转换
- 字段映射与模板：问题类型、项目、标签、优先级、自定义字段、描述内容均支持模板化
- JQL 查询：基于项目、标签、状态分类与解决时间等条件进行去重与复用
- 限流与错误处理：基于状态码的重试策略、可恢复错误与不可恢复错误区分
- 最佳实践与排障建议

## 项目结构
Jira 集成位于通知子系统中，核心文件组织如下：
- notify/jira/jira.go：Jira 通知器实现，负责请求构建、调用、重试与工作流转换
- notify/jira/types.go：Jira 请求/响应数据模型与序列化规则
- notify/jira/jira_test.go：单元测试，覆盖搜索、模板渲染、API 版本选择、描述格式校验、优先级模板等
- config/notifiers.go：Jira 配置结构体定义与校验（项目、问题类型、API 类型、字段等）
- config/receiver/receiver.go：接收器构建逻辑，将 Jira 配置实例化为通知器
- notify/util.go：通用通知工具，含 HTTP 客户端封装、重试器、模板函数与截断工具
- template/default.tmpl：默认模板集合，包含 jira.default.summary、jira.default.description、jira.default.priority 等
- docs/configuration.md：配置项说明与示例，涵盖 API URL、API 类型、字段、HTTP 认证等

```mermaid
graph TB
subgraph "通知层"
RC["接收器构建<br/>config/receiver/receiver.go"]
INT["集成包装<br/>notify/notify.go"]
JIRA["Jira 通知器<br/>notify/jira/jira.go"]
end
subgraph "配置层"
CFG["Jira 配置结构<br/>config/notifiers.go"]
DOC["配置文档<br/>docs/configuration.md"]
end
subgraph "模板层"
TPL["默认模板<br/>template/default.tmpl"]
end
subgraph "Jira 平台"
API2["REST API v2<br/>/rest/api/2/*"]
API3["REST API v3<br/>/rest/api/3/*"]
end
RC --> JIRA
CFG --> JIRA
TPL --> JIRA
JIRA --> API2
JIRA --> API3
DOC --> CFG
```

图表来源
- [config/receiver/receiver.go:108-110](file://config/receiver/receiver.go#L108-L110)
- [notify/jira/jira.go:51-64](file://notify/jira/jira.go#L51-L64)
- [config/notifiers.go:1032-1052](file://config/notifiers.go#L1032-L1052)
- [docs/configuration.md:1219-1290](file://docs/configuration.md#L1219-L1290)

章节来源
- [config/receiver/receiver.go:108-110](file://config/receiver/receiver.go#L108-L110)
- [config/notifiers.go:1032-1052](file://config/notifiers.go#L1032-L1052)
- [docs/configuration.md:1219-1290](file://docs/configuration.md#L1219-L1290)

## 核心组件
- Jira 通知器（Notifier）
  - 负责：构建请求体、搜索现有问题、创建或更新问题、执行工作流转换、处理重试与错误
  - 关键能力：API v2/v3 自动选择、摘要/描述长度截断、模板渲染、启用/禁用字段更新
- 数据模型（types）
  - issue、issueFields、issueSearch、issueTransitions、jiraDescription 等
  - 支持 v2 文本描述与 v3 ADF 结构化描述
- 配置结构（config.JiraConfig）
  - 包含项目、问题类型、摘要/描述模板、标签、优先级、自定义字段、工作流转换名称、API 类型与 URL、HTTP 客户端配置等
- 模板系统
  - 默认模板提供摘要、描述、优先级生成逻辑；支持自定义模板扩展
- 重试与错误处理（notify.Retrier）
  - 基于状态码判断是否重试，支持 5xx 与特定 4xx（如 429）以及上下文取消/超时

章节来源
- [notify/jira/jira.go:42-64](file://notify/jira/jira.go#L42-L64)
- [notify/jira/types.go:22-172](file://notify/jira/types.go#L22-L172)
- [config/notifiers.go:1025-1095](file://config/notifiers.go#L1025-L1095)
- [notify/util.go:236-319](file://notify/util.go#L236-L319)

## 架构总览
下图展示从告警到 Jira 的完整调用链路，包括搜索、创建/更新、转换与重试。

```mermaid
sequenceDiagram
participant AM as "AlertManager"
participant RC as "接收器构建"
participant JR as "Jira 通知器"
participant CL as "HTTP 客户端"
participant API as "Jira API"
AM->>RC : 解析路由与接收器配置
RC-->>AM : 返回 Jira 通知器实例
AM->>JR : 触发 Notify(告警组)
JR->>JR : 搜索现有问题(JQL)
JR->>CL : POST /search 或 /search/jql
CL->>API : 发送请求
API-->>CL : 返回匹配结果
CL-->>JR : 响应体
JR->>JR : 决策：新建或更新
JR->>CL : POST /issue 或 PUT /issue/{key}
CL->>API : 发送请求
API-->>CL : 响应
CL-->>JR : 响应体
JR->>JR : 获取转换ID(按状态)
JR->>CL : POST /issue/{key}/transitions
CL->>API : 发送请求
API-->>CL : 响应
CL-->>JR : 响应体
JR-->>AM : 返回是否可恢复错误
```

图表来源
- [notify/jira/jira.go:67-128](file://notify/jira/jira.go#L67-L128)
- [notify/jira/jira.go:218-271](file://notify/jira/jira.go#L218-L271)
- [notify/jira/jira.go:306-366](file://notify/jira/jira.go#L306-L366)
- [notify/jira/jira.go:368-410](file://notify/jira/jira.go#L368-L410)

## 详细组件分析

### 组件一：Jira 通知器（Notifier）
- 职责
  - 依据分组键与模板数据准备请求体
  - 自动选择 API v2/v3 搜索端点
  - 控制摘要/描述字段在更新时的启用/禁用
  - 执行工作流转换（重新开启/关闭）
  - 基于状态码进行可恢复错误判定与重试
- 关键流程
  - 搜索现有问题：构造 JQL，调用搜索接口，返回最合适的旧问题
  - 创建/更新：根据是否已有问题决定 POST/PUT；按配置裁剪摘要/描述
  - 转换：查询可用转换列表，按当前状态选择对应转换并提交
  - 错误：通过 Retrier 判断是否可重试，并返回原因类别

```mermaid
flowchart TD
Start(["进入 Notify"]) --> Build["准备模板数据与请求体"]
Build --> Search["搜索现有问题(JQL)"]
Search --> HasOld{"是否存在旧问题？"}
HasOld --> |否| Create["POST /issue 创建新问题"]
HasOld --> |是| Update["PUT /issue/{key} 更新摘要/描述(可选)"]
Create --> TransSel["按状态选择转换"]
Update --> TransSel
TransSel --> TransGet["GET /transitions 获取转换ID"]
TransGet --> TransPost["POST /transitions 提交转换"]
TransPost --> End(["完成/返回是否可恢复错误"])
```

图表来源
- [notify/jira/jira.go:67-128](file://notify/jira/jira.go#L67-L128)
- [notify/jira/jira.go:218-271](file://notify/jira/jira.go#L218-L271)
- [notify/jira/jira.go:306-366](file://notify/jira/jira.go#L306-L366)

章节来源
- [notify/jira/jira.go:67-128](file://notify/jira/jira.go#L67-L128)
- [notify/jira/jira.go:218-271](file://notify/jira/jira.go#L218-L271)
- [notify/jira/jira.go:306-366](file://notify/jira/jira.go#L306-L366)

### 组件二：数据模型与序列化（types）
- issue/issueFields：承载项目、问题类型、摘要、描述、标签、优先级、状态、解析/状态字段
- issueSearch/issueSearchResult：搜索请求与响应结构
- issueTransitions：转换列表
- jiraDescription：兼容 v2 文本与 v3 ADF 的描述字段
- 自定义序列化：将 Fields 中的自定义字段合并进输出 JSON

```mermaid
classDiagram
class issue {
+string Key
+issueFields Fields
+idNameValue Transition
}
class issueFields {
+jiraDescription Description
+idNameValue Issuetype
+string[] Labels
+idNameValue Priority
+issueProject Project
+idNameValue Resolution
+string Summary
+issueStatus Status
+map~string,any~ Fields
}
class issueProject {
+string Key
}
class issueStatus {
+string Name
+struct StatusCategory
}
class issueSearch {
+string JQL
+int MaxResults
+string[] Fields
}
class issueSearchResult {
+issue[] Issues
}
class issueTransitions {
+idNameValue[] Transitions
}
class jiraDescription {
+string StringDescription
+RawJSONDescription
}
class idNameValue {
+string ID
+string Name
}
issue --> issueFields
issueFields --> issueProject
issueFields --> issueStatus
issueFields --> jiraDescription
issue --> issueSearchResult
issue --> issueTransitions
```

图表来源
- [notify/jira/types.go:22-172](file://notify/jira/types.go#L22-L172)

章节来源
- [notify/jira/types.go:22-172](file://notify/jira/types.go#L22-L172)

### 组件三：配置结构与模板（config.JiraConfig 与默认模板）
- 配置项要点
  - api_url：完整 API 路径必须包含
  - api_type：auto/cloud/datacenter，自动识别 Cloud（v3）与 DC（v2）
  - project、issue_type：必填
  - summary/description：支持模板与启用/禁用更新
  - labels、priority、fields：模板化与自定义字段
  - resolve_transition、reopen_transition、reopen_duration、wont_fix_resolution：工作流控制
  - http_config：通过 Authorization 头或基础认证传递 PAT
- 默认模板
  - jira.default.summary：基于告警状态与标签生成
  - jira.default.description：Markdown 格式汇总告警列表
  - jira.default.priority：按 severity 生成优先级

```mermaid
flowchart TD
Cfg["Jira 配置<br/>config/notifiers.go"] --> Build["构建请求体<br/>notify/jira/jira.go"]
Tpl["默认模板<br/>template/default.tmpl"] --> Build
Build --> Out["发送请求至 Jira API"]
```

图表来源
- [config/notifiers.go:1032-1095](file://config/notifiers.go#L1032-L1095)
- [template/default.tmpl:176-213](file://template/default.tmpl#L176-L213)
- [notify/jira/jira.go:130-216](file://notify/jira/jira.go#L130-L216)

章节来源
- [config/notifiers.go:1032-1095](file://config/notifiers.go#L1032-L1095)
- [template/default.tmpl:176-213](file://template/default.tmpl#L176-L213)
- [notify/jira/jira.go:130-216](file://notify/jira/jira.go#L130-L216)

### 组件四：搜索与 JQL 设计
- 条件构造
  - 可选排除“不再修复”的解决结果
  - 若为“正在触发”，搜索未完成且（可选）最近解决时间内的问题
  - 若为“已解决”，仅搜索未完成的问题
  - 过滤条件：project、labels（包含分组哈希标签）
- 排序与去重
  - 按状态升序、解决时间降序，取前若干条，通常只取最新一条

```mermaid
flowchart TD
S["开始搜索"] --> WontFix{"是否配置不再修复？"}
WontFix --> |是| Exclude["排除该解决结果"]
WontFix --> |否| Open["statusCategory != Done"]
Exclude --> Open
Open --> Fire{"是否正在触发？"}
Fire --> |是| Reopen["可选：resolutiondate >= -N分钟"]
Fire --> |否| Done["statusCategory != Done"]
Reopen --> Proj["project=... and labels=ALERT{hash}"]
Done --> Proj
Proj --> Order["order by status ASC,resolutiondate DESC"]
Order --> Limit["限制返回数量"]
Limit --> Return["返回最合适的旧问题"]
```

图表来源
- [notify/jira/jira.go:218-271](file://notify/jira/jira.go#L218-L271)

章节来源
- [notify/jira/jira.go:218-271](file://notify/jira/jira.go#L218-L271)

### 组件五：API v2/v3 自动选择与描述格式
- 自动选择逻辑
  - api_type=datacenter：始终使用 v2 /search
  - api_type=cloud 或 auto 且主机以 atlassian.net 结尾：使用 v3 /search/jql
  - 其他情况：使用 v2 /search
- 描述格式
  - v2：字符串描述
  - v3：ADF JSON（结构化），需校验 JSON 合法性

章节来源
- [notify/jira/jira.go:273-304](file://notify/jira/jira.go#L273-L304)
- [notify/jira/types.go:112-172](file://notify/jira/types.go#L112-L172)
- [notify/jira/jira_test.go:1251-1329](file://notify/jira/jira_test.go#L1251-L1329)

### 组件六：优先级、分配与通知
- 优先级
  - 默认模板按 severity 生成优先级（critical->High，warning->Medium，info->Low）
- 分配与通知
  - 通知器不直接处理分配与通知，但可通过 labels、custom fields 与工作流转换配合实现
  - 建议：利用 labels 标记分组，结合项目/组件/版本字段与工作流转换实现自动化流转

章节来源
- [template/default.tmpl:188-213](file://template/default.tmpl#L188-L213)
- [notify/jira/jira.go:206-215](file://notify/jira/jira.go#L206-L215)

### 组件七：模板系统与动态字段
- 模板渲染
  - 使用模板函数渲染摘要、描述、优先级、标签、自定义字段
  - 支持复杂嵌套结构（数组、对象）作为自定义字段值
- 动态字段
  - fields 中的键值对支持模板表达式，运行时替换为实际值

章节来源
- [notify/jira/jira.go:130-216](file://notify/jira/jira.go#L130-L216)
- [notify/jira/jira_test.go:332-467](file://notify/jira/jira_test.go#L332-L467)

### 组件八：限流、错误处理与重试
- 重试策略
  - 5xx 始终重试
  - 429（Too Many Requests）纳入重试
  - 其他 4xx 不重试，除非显式加入 RetryCodes
- 错误原因分类
  - 客户端错误、服务端错误、上下文取消/超时
- 截断与安全
  - 摘要最大字符数限制
  - 描述最大字符数限制（v2 文本或 v3 JSON）

章节来源
- [notify/jira/jira.go:62-63](file://notify/jira/jira.go#L62-L63)
- [notify/jira/jira.go:368-410](file://notify/jira/jira.go#L368-L410)
- [notify/util.go:236-319](file://notify/util.go#L236-L319)

## 依赖分析
- 组件耦合
  - Jira 通知器依赖配置结构、模板系统与 HTTP 工具
  - 接收器构建器将配置转换为具体通知器实例
- 外部依赖
  - Jira REST API（v2/v3）
  - Prometheus 模板引擎与通知工具集

```mermaid
graph LR
CFG["Jira 配置<br/>config/notifiers.go"] --> JR["Jira 通知器<br/>notify/jira/jira.go"]
TPL["模板系统<br/>template/default.tmpl"] --> JR
UT["通知工具<br/>notify/util.go"] --> JR
JR --> API["Jira REST API"]
```

图表来源
- [config/notifiers.go:1032-1095](file://config/notifiers.go#L1032-L1095)
- [notify/jira/jira.go:51-64](file://notify/jira/jira.go#L51-L64)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)

章节来源
- [config/notifiers.go:1032-1095](file://config/notifiers.go#L1032-L1095)
- [notify/jira/jira.go:51-64](file://notify/jira/jira.go#L51-L64)
- [notify/util.go:42-52](file://notify/util.go#L42-L52)

## 性能考虑
- 搜索效率
  - 使用精确 JQL 与 labels 标记减少扫描范围
  - 限制搜索返回条数
- 请求优化
  - 复用 HTTP 客户端，启用连接复用
  - 仅在必要时更新摘要/描述，避免不必要的写放大
- 模板渲染
  - 尽量简化模板，避免深层循环与复杂计算
- 限流与退避
  - 遵循 429 重试策略，避免对上游造成压力

## 故障排查指南
- 常见问题与定位
  - 无法找到转换名称：检查工作流转换名称是否与语言设置一致
  - API v3 描述 JSON 非法：确认 ADF JSON 合法性
  - 401/403 认证失败：核对 PAT 是否正确注入到 Authorization 头或基础认证
  - 429 限流：增加重试间隔或降低并发
- 日志与追踪
  - 使用通知器日志记录分组键、JQL、请求路径与状态码
  - 通过 Retrier 返回的原因类别快速定位错误类型

章节来源
- [notify/jira/jira.go:306-327](file://notify/jira/jira.go#L306-L327)
- [notify/jira/jira_test.go:800-865](file://notify/jira/jira_test.go#L800-L865)
- [notify/jira/jira_test.go:1251-1329](file://notify/jira/jira_test.go#L1251-L1329)
- [notify/util.go:236-319](file://notify/util.go#L236-L319)

## 结论
Jira 集成在 AlertManager 中提供了完整的告警到问题的自动化闭环：通过灵活的模板系统与配置，既能满足多样的字段映射需求，又能适配不同版本的 Jira API。配合完善的重试与错误分类机制，可在高并发与限流场景下保持稳定。建议在生产环境遵循最佳实践，合理设计 JQL、工作流与模板，确保问题创建与流转的准确性与时效性。

## 附录

### A. 配置项速查（节选）
- api_url：Jira REST API 完整路径（包含版本号）
- api_type：auto/cloud/datacenter
- project：问题所属项目键
- issue_type：问题类型（如 Bug/Task/Story）
- summary/description：模板与启用/禁用更新
- labels：标签列表（支持模板）
- priority：优先级（支持模板）
- fields：自定义字段（支持复杂结构）
- resolve_transition/reopen_transition：工作流转换名称
- reopen_duration/wont_fix_resolution： reopen 相关控制
- http_config：认证配置（Cloud 使用基础认证，DC 使用 Authorization 头）

章节来源
- [docs/configuration.md:1219-1290](file://docs/configuration.md#L1219-L1290)
- [config/notifiers.go:1032-1095](file://config/notifiers.go#L1032-L1095)