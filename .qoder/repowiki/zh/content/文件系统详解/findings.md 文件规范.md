# findings.md 文件规范

<cite>
**本文引用的文件**
- [findings.md 模板（根目录）](file://templates/findings.md)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md)
- [task_plan.md 模板](file://templates/task_plan.md)
- [task_plan.md 模板（插件目录）](file://planning-with-files/templates/task_plan.md)
- [工作流图](file://docs/workflow.md)
- [快速开始指南](file://docs/quickstart.md)
- [参考：Manus 上下文工程原则](file://planning-with-files/reference.md)
- [示例：文件模式实战](file://examples/README.md)
- [示例：文件模式实战（插件目录）](file://planning-with-files/examples.md)
- [README](file://README.md)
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
本文件为 findings.md 的权威规范，定义其在“基于文件的规划与知识存储”体系中的角色、结构、更新规则与协作关系。findings.md 是研究发现与技术决策的知识库，作为“外置记忆”，用于持久化存储每次发现与决策，避免受限上下文窗口导致的信息丢失。它与 task_plan.md 和 progress.md 协同，构成 Manus 风格的三文件规划模式。

## 项目结构
- 根目录与插件目录均提供相同的 findings.md 模板，确保在不同安装方式下一致可用。
- 与之配套的是 task_plan.md 模板，以及工作流、快速开始等文档，共同描述三文件协作机制。

```mermaid
graph TB
A["根目录 templates/"] --> B["findings.md 模板"]
A --> C["task_plan.md 模板"]
D["插件目录 planning-with-files/templates/"] --> E["findings.md 模板"]
D --> F["task_plan.md 模板"]
G["docs/"] --> H["workflow.md 工作流图"]
G --> I["quickstart.md 快速开始"]
J["planning-with-files/reference.md"] --> K["Manus 原则与文件类型"]
L["examples/README.md"] --> M["三文件实战示例"]
N["planning-with-files/examples.md"] --> O["更多用例与错误恢复"]
```

图表来源
- [findings.md 模板（根目录）](file://templates/findings.md#L1-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L1-L96)
- [task_plan.md 模板](file://templates/task_plan.md#L1-L133)
- [task_plan.md 模板（插件目录）](file://planning-with-files/templates/task_plan.md#L1-L133)
- [工作流图](file://docs/workflow.md#L1-L210)
- [快速开始指南](file://docs/quickstart.md#L1-L163)
- [参考：Manus 上下文工程原则](file://planning-with-files/reference.md#L1-L219)
- [示例：文件模式实战](file://examples/README.md#L1-L636)
- [示例：文件模式实战（插件目录）](file://planning-with-files/examples.md#L1-L203)

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L1-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L1-L96)
- [task_plan.md 模板](file://templates/task_plan.md#L1-L133)
- [task_plan.md 模板（插件目录）](file://planning-with-files/templates/task_plan.md#L1-L133)
- [工作流图](file://docs/workflow.md#L1-L210)
- [快速开始指南](file://docs/quickstart.md#L1-L163)
- [参考：Manus 上下文工程原则](file://planning-with-files/reference.md#L1-L219)
- [示例：文件模式实战](file://examples/README.md#L1-L636)
- [示例：文件模式实战（插件目录）](file://planning-with-files/examples.md#L1-L203)

## 核心组件
- 研究发现记录区：记录从搜索、阅读、浏览中获得的关键信息，特别是多模态内容（图片、浏览器结果）需立即文本化。
- 技术决策区：以表格形式记录重大技术选择及理由，便于回溯与复用。
- 问题与解决区：记录遇到的问题及其尝试次数与最终解决方法，形成可追溯的错误日志。
- 资源链接区：保存 URL、文件路径、API 参考等，便于后续检索。
- 视觉/浏览器发现区：针对截图、PDF、浏览器结果等视觉内容，必须立即转化为文字描述。
- 2-Action 规则提醒：每完成两次“查看/浏览器/搜索”操作后，必须更新 findings.md，防止视觉信息在上下文重置时丢失。

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L23-L86)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L23-L86)

## 架构总览
findings.md 在三文件体系中的定位是“知识存储中心”。它与 task_plan.md（路线图）、progress.md（会话日志）协同工作，通过钩子与流程约束，确保信息不被遗忘且可追溯。

```mermaid
graph TB
subgraph "三文件体系"
TP["task_plan.md<br/>路线图与进度"]
FD["findings.md<br/>研究发现与决策"]
PG["progress.md<br/>会话日志与测试结果"]
end
subgraph "钩子与流程"
PRE["PreToolUse 钩子<br/>读取 task_plan.md 刷新注意力"]
POST["PostToolUse 钩子<br/>提醒更新阶段状态"]
STOP["Stop 钩子<br/>验证所有阶段完成"]
RULE["2-Action 规则<br/>每2次视图/浏览器/搜索后更新"]
end
TP <-- "PreToolUse 钩子读取" --> PRE
FD -. "2-Action 规则触发" .-> RULE
TP --> POST
TP --> STOP
FD --> PG
```

图表来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [findings.md 模板（根目录）](file://templates/findings.md#L88-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L88-L96)

章节来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [README](file://README.md#L158-L164)

## 详细组件分析

### 组件一：研究发现记录格式
- 内容要点
  - 关键发现：来自网络搜索、文档阅读、探索过程中的核心信息。
  - 多模态捕获：对图片、PDF、浏览器结果等视觉内容，必须立即转为文字描述。
  - 更新时机：遵循 2-Action 规则，在完成两次“查看/浏览器/搜索”后立即更新。
- 记录建议
  - 使用简洁条目，突出“发现点 + 影响”。
  - 对复杂发现，补充“背景/动机/替代方案”以便回看。
- 示例参考
  - 实战示例展示了“Python argparse 子命令模式”、“JSON 文件持久化”等发现如何被记录与演进。

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L23-L34)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L23-L34)
- [示例：文件模式实战](file://examples/README.md#L241-L284)

### 组件二：技术决策文档标准
- 结构要求
  - 表格字段：决策项、理由。
  - 更新时机：每次做出重大技术选择时更新。
- 决策质量
  - 明确“为什么选这个方案”，包含权衡（如易用性 vs 可扩展性）。
  - 与研究发现保持关联，便于溯源。
- 示例参考
  - 实战示例中“使用 JSON 存储 + argparse 子命令”的决策，均以表格形式记录并给出理由。

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L36-L48)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L36-L48)
- [示例：文件模式实战](file://examples/README.md#L241-L284)

### 组件三：资源链接管理
- 内容要点
  - 保存 URL、文件路径、API 文档、参考实现等。
  - 便于后续检索与交叉引用。
- 维护策略
  - 发现即添加；定期整理重复或失效链接。
  - 与研究发现区联动，标注“参考自某发现”。

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L63-L73)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L63-L73)

### 组件四：2-Action 规则应用机制
- 规则说明
  - 每完成两次“查看/浏览器/搜索”操作后，必须更新 findings.md。
  - 这是为了防止视觉信息在上下文重置时丢失。
- 执行策略
  - 设置显式提醒（如“每2次视图/搜索后更新”）。
  - 将“立即捕获”作为默认动作，减少认知负担。
- 流程图

```mermaid
flowchart TD
Start(["开始一次工具调用"]) --> CheckType["是否为查看/浏览器/搜索？"]
CheckType --> |否| Continue["继续其他操作"]
CheckType --> |是| IncCount["计数器+1"]
IncCount --> Count2{"计数器==2？"}
Count2 --> |否| Continue
Count2 --> |是| Update["立即更新 findings.md"]
Update --> Reset["计数器清零"]
Reset --> Continue
```

图表来源
- [findings.md 模板（根目录）](file://templates/findings.md#L88-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L88-L96)
- [工作流图](file://docs/workflow.md#L126-L136)

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L88-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L88-L96)
- [工作流图](file://docs/workflow.md#L126-L136)

### 组件五：与 task_plan.md 的协作关系
- 启动顺序
  - 先创建 task_plan.md，再创建 findings.md 与 progress.md。
- 更新节奏
  - task_plan.md：阶段完成后更新状态与决策；findings.md：每次重大发现或满足 2-Action 规则时更新。
- 注意力刷新
  - PreToolUse 钩子会在执行写入/编辑/终端前自动读取 task_plan.md，帮助刷新目标与优先级。
- 错误处理
  - 任何错误都应在 task_plan.md 的“错误记录”与 progress.md 的“错误日志”中同步记录，并注明尝试次数与解决方法。

```mermaid
sequenceDiagram
participant U as "用户/代理"
participant TP as "task_plan.md"
participant FD as "findings.md"
participant PG as "progress.md"
participant Hook as "PreToolUse 钩子"
U->>TP : 创建任务计划
U->>FD : 创建研究发现
U->>PG : 创建会话日志
U->>FD : 发现新信息/技术决策
FD-->>U : 更新完成
U->>TP : 完成阶段后更新状态
TP-->>U : 状态变更
Hook->>TP : 执行前读取以刷新注意力
U->>PG : 记录动作、测试、错误
PG-->>U : 日志更新
```

图表来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [task_plan.md 模板（根目录）](file://templates/task_plan.md#L1-L133)
- [task_plan.md 模板（插件目录）](file://planning-with-files/templates/task_plan.md#L1-L133)

章节来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [task_plan.md 模板（根目录）](file://templates/task_plan.md#L1-L133)
- [task_plan.md 模板（插件目录）](file://planning-with-files/templates/task_plan.md#L1-L133)

### 组件六：知识构建流程与版本管理
- 知识构建流程
  - 发现 → 决策 → 记录 → 回顾 → 优化迭代。
  - 每个阶段都应有明确的输出物与检查点。
- 版本管理建议
  - 采用“增量更新 + 标注时间戳”的方式，便于追踪变化。
  - 对重大决策保留历史版本，必要时进行对比分析。
  - 与 progress.md 的阶段性摘要配合，形成“过程 + 结果”的双轨记录。

章节来源
- [参考：Manus 上下文工程原则](file://planning-with-files/reference.md#L168-L176)
- [示例：文件模式实战](file://examples/README.md#L573-L594)

## 依赖关系分析
- 文件间依赖
  - findings.md 依赖 task_plan.md 的阶段状态与目标，以确保记录与整体进度一致。
  - progress.md 作为会话日志，与 findings.md 的决策与资源形成交叉引用。
- 钩子依赖
  - PreToolUse 钩子依赖 task_plan.md 的存在与更新，以实现“注意力刷新”。
  - Stop 钩子依赖 task_plan.md 的完成状态，以验证任务完整性。
- 2-Action 规则依赖
  - 依赖于工具调用的“查看/浏览器/搜索”行为统计，确保视觉信息不丢失。

```mermaid
graph LR
TP["task_plan.md"] --> PRE["PreToolUse 钩子"]
TP --> POST["PostToolUse 钩子"]
TP --> STOP["Stop 钩子"]
FD["findings.md"] --> RULE["2-Action 规则"]
FD --> PG["progress.md"]
RULE --> FD
PRE --> TP
POST --> TP
STOP --> TP
```

图表来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [findings.md 模板（根目录）](file://templates/findings.md#L88-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L88-L96)

章节来源
- [工作流图](file://docs/workflow.md#L115-L158)

## 性能考量
- 记忆卸载：将“易失的上下文”迁移到“持久的文件系统”，降低 KV 缓存失效风险。
- 信息密度控制：仅记录关键发现与决策，避免冗余信息污染。
- 自动化提醒：通过 2-Action 规则与钩子减少手动记忆负担，提升一致性。
- 会话恢复：结合技能的会话恢复能力，即使上下文被清理，也能在下次会话中恢复未同步的工作。

章节来源
- [参考：Manus 上下文工程原则](file://planning-with-files/reference.md#L27-L41)
- [README](file://README.md#L119-L144)

## 故障排查指南
- 常见问题
  - 忘记更新 findings.md：设置固定提醒（如“每2次视图/搜索后更新”），并在工作流图中标注该规则。
  - 决策缺乏理由：在技术决策区补充“为什么选这个方案”，并与研究发现建立链接。
  - 错误未记录：强制记录所有错误，包括已快速修复的，注明尝试次数与解决方法。
  - 与 task_plan.md 不一致：在完成阶段后，同步更新 task_plan.md 的状态与决策，并在 findings.md 中补充理由。
- 解决步骤
  - 检查 2-Action 规则是否被触发。
  - 对照 task_plan.md 的阶段状态，核对 findings.md 的记录是否完整。
  - 在 progress.md 中补充错误日志与测试结果，形成闭环。

章节来源
- [工作流图](file://docs/workflow.md#L150-L158)
- [快速开始指南](file://docs/quickstart.md#L146-L155)
- [示例：文件模式实战](file://examples/README.md#L595-L625)

## 结论
findings.md 作为研究发现与技术决策的知识存储中心，通过严格的结构化记录与 2-Action 规则，确保信息不被上下文限制所吞噬。与 task_plan.md、progress.md 的协同，以及钩子机制的支持，使其成为 Manus 风格三文件规划模式中不可或缺的一环。遵循本文规范，可显著提升复杂任务的可追踪性、可复用性与可交付性。

## 附录

### 记录模板与格式规范
- 研究发现区
  - 条目格式：简要描述 + 影响/用途
  - 更新频率：每完成两次“查看/浏览器/搜索”
- 技术决策区
  - 表格字段：决策项、理由
  - 更新频率：每次重大技术选择
- 问题与解决区
  - 表格字段：问题、尝试次数、解决方法
  - 更新频率：每次错误发生
- 资源链接区
  - 条目格式：名称 + 链接/路径
  - 更新频率：发现即添加
- 视觉/浏览器发现区
  - 条目格式：截图/页面描述 + 关键信息提取
  - 更新频率：立即更新

章节来源
- [findings.md 模板（根目录）](file://templates/findings.md#L8-L96)
- [findings.md 模板（插件目录）](file://planning-with-files/templates/findings.md#L8-L96)

### 更新策略
- 启动阶段：先创建 task_plan.md，再创建 findings.md 与 progress.md。
- 进行阶段：每完成两次“查看/浏览器/搜索”后，立即更新 findings.md；每完成一个阶段，更新 task_plan.md 与 progress.md。
- 注意力刷新：PreToolUse 钩子会在执行写入/编辑/终端前自动读取 task_plan.md。
- 完成阶段：Stop 钩子会验证 task_plan.md 的完成状态，确保无遗漏。

章节来源
- [工作流图](file://docs/workflow.md#L115-L158)
- [快速开始指南](file://docs/quickstart.md#L79-L106)

### 实际使用示例
- 示例一：命令行待办应用
  - 从需求理解到技术决策（argparse + JSON），再到实现与测试，三文件协同贯穿始终。
- 示例二：错误恢复模式
  - 展示了“记录错误 → 分析原因 → 修正 → 验证”的完整闭环，强调“不要隐藏失败”。

章节来源
- [示例：文件模式实战](file://examples/README.md#L5-L636)
- [示例：文件模式实战（插件目录）](file://planning-with-files/examples.md#L161-L203)