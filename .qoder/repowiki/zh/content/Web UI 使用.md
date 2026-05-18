# Web UI 使用

<cite>
**本文引用的文件**
- [Main.elm](file://ui/app/src/Main.elm)
- [Types.elm](file://ui/app/src/Types.elm)
- [Parsing.elm](file://ui/app/src/Parsing.elm)
- [Api.elm](file://ui/app/src/Utils/Api.elm)
- [AlertView.elm](file://ui/app/src/Views/AlertList/AlertView.elm)
- [FilterBar.Views.elm](file://ui/app/src/Views/FilterBar/Views.elm)
- [NavBar.Views.elm](file://ui/app/src/Views/NavBar/Views.elm)
- [Silences.Api.elm](file://ui/app/src/Silences/Api.elm)
- [Status.Api.elm](file://ui/app/src/Status/Api.elm)
- [Keyboard.elm](file://ui/app/src/Utils/Keyboard.elm)
- [Settings.Views.elm](file://ui/app/src/Views/Settings/Views.elm)
- [Dialog.elm](file://ui/app/src/Views/Shared/Dialog.elm)
- [SilencePreview.elm](file://ui/app/src/Views/Shared/SilencePreview.elm)
- [Alerts.page.tsx](file://ui/mantine-ui/src/pages/Alerts.page.tsx)
- [Silences.page.tsx](file://ui/mantine-ui/src/pages/Silences.page.tsx)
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
本指南面向 Alertmanager Web UI 的使用者，系统讲解界面布局与功能分区（告警列表、静默管理、配置查看、状态监控等），并结合前端实现细节，说明告警查看与管理、静默创建与编辑、配置查看与导出、状态页面信息展示、界面定制与个性化设置、快捷键与效率技巧、常见操作场景步骤以及与后端 API 的交互关系。

## 项目结构
Web UI 由两套实现并存：
- Elm 前端应用：负责核心交互、路由、数据请求与视图渲染。
- Mantine UI 前端页面：当前处于占位或早期阶段，用于后续迁移与扩展。

Elm 应用采用模块化组织，按功能划分为 Views、Utils、Data 等目录；通过统一的路由解析器进行页面导航，并通过 Utils.Api 封装 HTTP 请求。

```mermaid
graph TB
subgraph "Elm 前端应用"
MAIN["Main.elm<br/>应用入口与初始化"]
TYPES["Types.elm<br/>类型定义与消息模型"]
PARSING["Parsing.elm<br/>URL 解析与路由"]
NAV["NavBar.Views.elm<br/>导航栏"]
ALERTVIEW["AlertView.elm<br/>告警项视图"]
FILTERBAR["FilterBar.Views.elm<br/>过滤条"]
SILENCE_API["Silences.Api.elm<br/>静默 API"]
STATUS_API["Status.Api.elm<br/>状态 API"]
UTILS_API["Utils.Api.elm<br/>HTTP 工具"]
KEYBOARD["Keyboard.elm<br/>键盘事件"]
SETTINGS["Settings.Views.elm<br/>设置页"]
DIALOG["Dialog.elm<br/>对话框"]
PREVIEW["SilencePreview.elm<br/>静默预览"]
end
subgraph "Mantine UI 页面"
ALERTS_PAGE["Alerts.page.tsx<br/>占位页面"]
SILENCES_PAGE["Silences.page.tsx<br/>占位页面"]
end
MAIN --> TYPES
MAIN --> PARSING
MAIN --> NAV
MAIN --> ALERTVIEW
MAIN --> FILTERBAR
MAIN --> SILENCE_API
MAIN --> STATUS_API
MAIN --> UTILS_API
MAIN --> KEYBOARD
MAIN --> SETTINGS
MAIN --> DIALOG
MAIN --> PREVIEW
ALERTS_PAGE -. 迁移目标 .-> ALERTVIEW
SILENCES_PAGE -. 迁移目标 .-> SILENCE_API
```

图表来源
- [Main.elm:1-160](file://ui/app/src/Main.elm#L1-L160)
- [Types.elm:1-63](file://ui/app/src/Types.elm#L1-L63)
- [Parsing.elm:1-57](file://ui/app/src/Parsing.elm#L1-L57)
- [NavBar.Views.elm:1-88](file://ui/app/src/Views/NavBar/Views.elm#L1-L88)
- [AlertView.elm:1-173](file://ui/app/src/Views/AlertList/AlertView.elm#L1-L173)
- [FilterBar.Views.elm:1-173](file://ui/app/src/Views/FilterBar/Views.elm#L1-L173)
- [Silences.Api.elm:1-62](file://ui/app/src/Silences/Api.elm#L1-L62)
- [Status.Api.elm:1-32](file://ui/app/src/Status/Api.elm#L1-L32)
- [Utils.Api.elm:1-104](file://ui/app/src/Utils/Api.elm#L1-L104)
- [Keyboard.elm:1-30](file://ui/app/src/Utils/Keyboard.elm#L1-L30)
- [Settings.Views.elm:1-43](file://ui/app/src/Views/Settings/Views.elm#L1-L43)
- [Dialog.elm:1-45](file://ui/app/src/Views/Shared/Dialog.elm#L1-L45)
- [SilencePreview.elm:1-34](file://ui/app/src/Views/Shared/SilencePreview.elm#L1-L34)
- [Alerts.page.tsx:1-10](file://ui/mantine-ui/src/pages/Alerts.page.tsx#L1-L10)
- [Silences.page.tsx:1-10](file://ui/mantine-ui/src/pages/Silences.page.tsx#L1-L10)

章节来源
- [Main.elm:1-160](file://ui/app/src/Main.elm#L1-L160)
- [Types.elm:1-63](file://ui/app/src/Types.elm#L1-L63)
- [Parsing.elm:1-57](file://ui/app/src/Parsing.elm#L1-L57)

## 核心组件
- 应用入口与初始化：负责读取运行时参数（如生产模式、默认创建者、首日设置）、构建初始模型、注册 URL 变更监听与导航。
- 路由与导航：基于 URL Parser 解析 hash 路由，支持告警列表、静默列表/新建/编辑/查看、状态页、设置页等。
- 视图层：包含导航栏、过滤条、告警列表项、静默表单与列表、状态页、设置页等。
- 数据层：封装 HTTP 请求（GET/POST/DELETE），统一错误处理与响应解码。
- 键盘与快捷键：提供键盘事件绑定，便于快速输入与操作。
- 对话框与预览：提供通用对话框组件与静默影响的告警预览。

章节来源
- [Main.elm:45-124](file://ui/app/src/Main.elm#L45-L124)
- [Types.elm:13-51](file://ui/app/src/Types.elm#L13-L51)
- [Parsing.elm:15-56](file://ui/app/src/Parsing.elm#L15-L56)
- [Utils.Api.elm:60-104](file://ui/app/src/Utils/Api.elm#L60-L104)
- [Keyboard.elm:22-29](file://ui/app/src/Utils/Keyboard.elm#L22-L29)
- [Dialog.elm:16-44](file://ui/app/src/Views/Shared/Dialog.elm#L16-L44)
- [SilencePreview.elm:12-33](file://ui/app/src/Views/Shared/SilencePreview.elm#L12-L33)

## 架构总览
Web UI 通过浏览器应用入口启动，解析 URL 并根据路由切换视图；各视图通过 Utils.Api 发起对后端 API 的请求，接收 JSON 响应并更新本地状态，最终渲染到页面。

```mermaid
sequenceDiagram
participant U as "用户"
participant M as "Main.elm"
participant P as "Parsing.elm"
participant V as "视图模块"
participant A as "Utils.Api.elm"
participant S as "后端 API"
U->>M : 打开页面/点击链接
M->>P : 解析 URL 为路由
P-->>M : 返回路由与查询参数
M->>V : 初始化/更新模型并渲染
V->>A : 发送 HTTP 请求(GET/POST/DELETE)
A->>S : 调用 /api/v2 下对应接口
S-->>A : 返回 JSON 响应
A-->>V : 解码并映射为 ApiData
V-->>U : 更新 UI 展示
```

图表来源
- [Main.elm:22-42](file://ui/app/src/Main.elm#L22-L42)
- [Parsing.elm:15-56](file://ui/app/src/Parsing.elm#L15-L56)
- [Utils.Api.elm:60-104](file://ui/app/src/Utils/Api.elm#L60-L104)

## 详细组件分析

### 导航与布局
- 导航栏包含“告警”“静默”“状态”“设置”等标签，当前路由激活态高亮；在非静默表单页显示“新建静默”按钮。
- 顶部品牌名可作为首页跳转入口。

章节来源
- [NavBar.Views.elm:9-34](file://ui/app/src/Views/NavBar/Views.elm#L9-L34)
- [NavBar.Views.elm:50-88](file://ui/app/src/Views/NavBar/Views.elm#L50-L88)

### 告警列表与筛选
- 告警列表项展示标题、注解展开、生成器链接、静默按钮、抑制/静默状态图标、标签按钮等。
- 支持从标签快速添加过滤条件，支持生成当前告警的静默链接。
- 过滤条支持自定义匹配器输入、回车添加、退格删除、示例提示、一键静默按钮。

```mermaid
flowchart TD
Start(["进入告警列表"]) --> Load["加载告警数据"]
Load --> Render["渲染告警项"]
Render --> ClickLabel["点击标签按钮"]
ClickLabel --> AddFilter["添加标签过滤器"]
AddFilter --> Apply["应用过滤器并刷新"]
Render --> ClickSilence["点击静默按钮"]
ClickSilence --> NewSilence["跳转至静默表单"]
Render --> ExpandNotes["展开注解"]
ExpandNotes --> ViewNotes["查看注解详情"]
```

图表来源
- [AlertView.elm:17-61](file://ui/app/src/Views/AlertList/AlertView.elm#L17-L61)
- [AlertView.elm:92-101](file://ui/app/src/Views/AlertList/AlertView.elm#L92-L101)
- [AlertView.elm:123-143](file://ui/app/src/Views/AlertList/AlertView.elm#L123-L143)
- [FilterBar.Views.elm:48-167](file://ui/app/src/Views/FilterBar/Views.elm#L48-L167)

章节来源
- [AlertView.elm:17-173](file://ui/app/src/Views/AlertList/AlertView.elm#L17-L173)
- [FilterBar.Views.elm:48-173](file://ui/app/src/Views/FilterBar/Views.elm#L48-L173)

### 静默管理
- 列表：支持查询静默，展示静默列表。
- 新建/编辑：从告警标签或过滤器快速生成静默参数，日期时间选择器支持周起始日设置。
- 删除：调用删除接口，返回成功/失败。
- 影响预览：展示将被该静默抑制的告警数量与列表。

```mermaid
sequenceDiagram
participant U as "用户"
participant F as "静默表单"
participant A as "Silences.Api.elm"
participant S as "后端 API"
U->>F : 填写静默参数
F->>A : create(apiUrl, PostableSilence)
A->>S : POST /api/v2/silences
S-->>A : 返回创建结果
A-->>F : 映射为 ApiData
F-->>U : 成功则跳转到静默详情
```

图表来源
- [Silences.Api.elm:33-46](file://ui/app/src/Silences/Api.elm#L33-L46)
- [Silences.Api.elm:48-62](file://ui/app/src/Silences/Api.elm#L48-L62)

章节来源
- [Silences.Api.elm:13-62](file://ui/app/src/Silences/Api.elm#L13-L62)
- [SilencePreview.elm:12-33](file://ui/app/src/Views/Shared/SilencePreview.elm#L12-L33)

### 状态监控
- 获取状态接口返回 Alertmanager 状态、集群状态等信息。
- 提供状态字符串转换工具，便于 UI 展示。

章节来源
- [Status.Api.elm:9-32](file://ui/app/src/Status/Api.elm#L9-L32)

### 设置与个性化
- 首日设置：支持选择周起始日（周一/周日/周六），保存于本地存储。
- 默认创建者：初始化模型时读取默认创建者字段，用于静默创建表单默认值。

章节来源
- [Settings.Views.elm:10-43](file://ui/app/src/Views/Settings/Views.elm#L10-L43)
- [Main.elm:62-105](file://ui/app/src/Main.elm#L62-L105)

### 对话框与通用组件
- 对话框：提供标题、正文、页脚与关闭回调，用于弹窗确认、提示等。
- 静默预览：根据 ApiData 渲染受影响告警数量与列表，或显示加载/错误状态。

章节来源
- [Dialog.elm:16-44](file://ui/app/src/Views/Shared/Dialog.elm#L16-L44)
- [SilencePreview.elm:12-33](file://ui/app/src/Views/Shared/SilencePreview.elm#L12-L33)

## 依赖分析
- 路由依赖：Parsing.elm 统一解析 hash 路由，Main.elm 在初始化与 URL 变更时调用解析器。
- 视图依赖：各视图模块通过 Types.elm 定义的消息类型与主循环通信。
- API 依赖：所有数据访问通过 Utils.Api.elm 统一封装，避免重复 HTTP 逻辑。
- 交互依赖：键盘事件通过 Utils.Keyboard.elm 提供，过滤条与表单复用键盘事件以提升效率。

```mermaid
graph LR
P["Parsing.elm"] --> T["Types.elm"]
M["Main.elm"] --> P
M --> T
M --> V["视图模块"]
V --> A["Utils.Api.elm"]
K["Keyboard.elm"] --> V
S1["Silences.Api.elm"] --> A
S2["Status.Api.elm"] --> A
```

图表来源
- [Parsing.elm:15-56](file://ui/app/src/Parsing.elm#L15-L56)
- [Main.elm:45-124](file://ui/app/src/Main.elm#L45-L124)
- [Utils.Api.elm:60-104](file://ui/app/src/Utils/Api.elm#L60-L104)
- [Keyboard.elm:22-29](file://ui/app/src/Utils/Keyboard.elm#L22-L29)
- [Silences.Api.elm:13-62](file://ui/app/src/Silences/Api.elm#L13-L62)
- [Status.Api.elm:9-32](file://ui/app/src/Status/Api.elm#L9-L32)

## 性能考虑
- 渲染优化：告警项使用内联样式减少层级，降低 Chrome 渲染层开销。
- 按需加载：过滤器与静默参数仅在需要时发起请求，避免不必要的网络往返。
- 本地存储：设置项保存在浏览器本地存储，减少每次请求带来的额外负担。
- 错误短路：HTTP 错误统一解析为可读字符串，避免未捕获异常导致的重渲染。

章节来源
- [AlertView.elm:28-33](file://ui/app/src/Views/AlertList/AlertView.elm#L28-L33)
- [Utils.Api.elm:24-58](file://ui/app/src/Utils/Api.elm#L24-L58)

## 故障排查指南
- 网络错误：检查 API 地址拼接是否正确，确认后端服务可达。
- 超时/格式错误：确认请求体与响应体 JSON 结构符合后端定义。
- URL 解析失败：确认 hash 路由格式与查询参数编码正确。
- 本地存储：若设置不生效，检查浏览器本地存储权限与容量。

章节来源
- [Utils.Api.elm:29-58](file://ui/app/src/Utils/Api.elm#L29-L58)
- [Parsing.elm:15-56](file://ui/app/src/Parsing.elm#L15-L56)
- [Main.elm:77-90](file://ui/app/src/Main.elm#L77-L90)

## 结论
Alertmanager Web UI 以 Elm 为核心，提供了清晰的模块划分与一致的交互体验。通过统一的路由与 API 封装，用户可以高效地完成告警查看与管理、静默创建与编辑、状态监控与设置调整等任务。建议在日常使用中充分利用过滤器、快捷键与预览功能，以提升操作效率。

## 附录

### 快捷键与效率技巧
- 过滤条输入：在过滤器输入框中直接输入匹配器表达式，按回车添加；按 Backspace 可删除最后一个过滤器。
- 示例提示：点击示例按钮快速填充常用匹配器。
- 静默一键创建：在过滤条或告警项中点击“静默”按钮，自动带入匹配参数。

章节来源
- [FilterBar.Views.elm:69-95](file://ui/app/src/Views/FilterBar/Views.elm#L69-L95)
- [FilterBar.Views.elm:170-173](file://ui/app/src/Views/FilterBar/Views.elm#L170-L173)
- [AlertView.elm:123-143](file://ui/app/src/Views/AlertList/AlertView.elm#L123-L143)

### 常见操作场景步骤
- 查看告警并按标签筛选
  1) 打开“告警”页面。
  2) 在过滤条输入标签匹配器（如键值对）。
  3) 按回车添加过滤器，列表自动刷新。
- 从告警创建静默
  1) 在告警项点击“静默”按钮。
  2) 在静默表单中确认/修改匹配器与时间范围。
  3) 提交创建，跳转到静默详情。
- 查看状态
  1) 点击“状态”标签。
  2) 查看集群与版本信息。
- 设置首日
  1) 点击“设置”标签。
  2) 选择“周一/周日/周六”。
  3) 关闭页面后下次打开生效。

章节来源
- [NavBar.Views.elm:18-32](file://ui/app/src/Views/NavBar/Views.elm#L18-L32)
- [AlertView.elm:123-143](file://ui/app/src/Views/AlertList/AlertView.elm#L123-L143)
- [Silences.Api.elm:33-46](file://ui/app/src/Silences/Api.elm#L33-L46)
- [Status.Api.elm:9-18](file://ui/app/src/Status/Api.elm#L9-L18)
- [Settings.Views.elm:17-26](file://ui/app/src/Views/Settings/Views.elm#L17-L26)

### 与后端 API 的交互关系
- API 基础路径：通过工具函数拼接为 /api/v2。
- 告警相关：GET /api/v2/alerts、POST /api/v2/alerts。
- 静默相关：GET /api/v2/silences、GET /api/v2/silence/{id}、POST /api/v2/silences、DELETE /api/v2/silence/{id}。
- 状态相关：GET /api/v2/status。

章节来源
- [Utils.Api.elm:93-104](file://ui/app/src/Utils/Api.elm#L93-L104)
- [Silences.Api.elm:13-62](file://ui/app/src/Silences/Api.elm#L13-L62)
- [Status.Api.elm:9-18](file://ui/app/src/Status/Api.elm#L9-L18)