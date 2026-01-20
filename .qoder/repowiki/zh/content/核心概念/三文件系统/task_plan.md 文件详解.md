# task_plan.md 文件详解

<cite>
**本文档引用的文件**
- [task_plan.md](file://templates/task_plan.md)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [README.md](file://README.md)
- [workflow.md](file://docs/workflow.md)
- [quickstart.md](file://docs/quickstart.md)
- [reference.md](file://planning-with-files/reference.md)
- [init-session.sh](file://scripts/init-session.sh)
- [check-complete.sh](file://scripts/check-complete.sh)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh)
- [README.md](file://examples/README.md)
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
task_plan.md 是“基于文件的任务规划”模式的核心文件之一，用于在复杂任务中建立可持久化的“工作记忆”。它将目标、阶段分解、关键问题、技术决策与错误追踪统一在一个文件中，确保在多次工具调用后仍能保持对目标的关注与进度可见性。该模式源自 Manus AI 的上下文工程实践，并在 Claude Code 等智能体平台中通过钩子（hooks）实现自动化提醒与完成校验。

本文件旨在帮助读者：
- 理解 task_plan.md 的结构设计与职责边界
- 掌握目标设定、当前阶段、阶段分解与状态转换的规范
- 明确关键问题与技术决策的记录方式
- 建立错误追踪与日志管理的最佳实践
- 通过 task_plan.md 实现持久化任务记忆与进度跟踪

## 项目结构
task_plan.md 所属的规划文件体系由三类文件组成：task_plan.md（路线图）、findings.md（研究与发现）、progress.md（会话日志与测试结果）。它们共同构成“基于文件的上下文工程”框架，贯穿任务从启动到交付的全过程。

```mermaid
graph TB
subgraph "规划文件体系"
TP["task_plan.md<br/>路线图与进度跟踪"]
FD["findings.md<br/>研究与决策"]
PG["progress.md<br/>会话日志与测试结果"]
end
subgraph "系统集成"
PRE["PreToolUse 钩子<br/>读取 task_plan.md 刷新注意力"]
POST["PostToolUse 钩子<br/>提醒更新阶段状态"]
STOP["Stop 钩子<br/>校验所有阶段完成"]
INIT["初始化脚本<br/>生成三文件模板"]
CHECK["完成检查脚本<br/>校验 task_plan.md 状态"]
end
TP --> PRE
TP --> POST
TP --> STOP
FD --> INIT
PG --> INIT
INIT --> TP
INIT --> FD
INIT --> PG
CHECK --> STOP
```

图表来源
- [workflow.md](file://docs/workflow.md#L1-L210)
- [quickstart.md](file://docs/quickstart.md#L1-L163)
- [init-session.sh](file://scripts/init-session.sh#L1-L121)
- [check-complete.sh](file://scripts/check-complete.sh#L1-L45)

章节来源
- [README.md](file://README.md#L85-L118)
- [workflow.md](file://docs/workflow.md#L1-L210)
- [quickstart.md](file://docs/quickstart.md#L1-L163)

## 核心组件
task_plan.md 的核心结构围绕以下模块展开：
- 目标（Goal）：清晰描述最终交付物，作为“北极星”
- 当前阶段（Current Phase）：快速定位当前所处阶段
- 阶段（Phases）：将任务拆分为 3–7 个可完成的阶段，每个阶段包含子任务与状态
- 关键问题（Key Questions）：贯穿任务过程中的重要决策点
- 技术决策（Decisions Made）：以表格形式记录重大技术选择及理由
- 错误追踪（Errors Encountered）：记录错误类型、尝试次数与解决方法
- 备注（Notes）：重申规则与提醒事项

章节来源
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)

## 架构总览
task_plan.md 在系统中的作用是“外部记忆”的中枢，通过钩子与脚本实现自动刷新、提醒与完成校验。其与 findings.md、progress.md 的关系如下：

```mermaid
graph LR
A["用户请求复杂任务"] --> B["创建 task_plan.md"]
B --> C["PreToolUse 钩子读取 task_plan.md 刷新注意力"]
C --> D["执行工具调用搜索/编辑/运行等"]
D --> E["PostToolUse 钩子提醒更新 task_plan.md 状态"]
D --> F["findings.md 记录研究与决策"]
D --> G["progress.md 记录动作与测试结果"]
D --> H["错误发生？记录于 task_plan.md 与 progress.md"]
E --> I["阶段完成后更新 task_plan.md 状态"]
I --> J["Stop 钩子或脚本校验是否全部完成"]
J --> K{"全部完成？"}
K --> |是| L["交付成果"]
K --> |否| M["继续迭代"]
```

图表来源
- [workflow.md](file://docs/workflow.md#L1-L210)
- [quickstart.md](file://docs/quickstart.md#L1-L163)
- [README.md](file://README.md#L104-L118)

章节来源
- [workflow.md](file://docs/workflow.md#L115-L158)
- [quickstart.md](file://docs/quickstart.md#L79-L107)

## 详细组件分析

### 目标（Goal）
- 明确性要求：用一句话清晰表达最终交付物，避免模糊表述
- 作用：作为“北极星”，在多次工具调用后仍能被重新读取以保持注意力聚焦
- 示例：创建一个支持增删查的 Python 命令行待办应用

章节来源
- [task_plan.md](file://templates/task_plan.md#L8-L14)
- [README.md](file://README.md#L69-L103)

### 当前阶段（Current Phase）
- 内容：标识当前正在执行的阶段名称（如 Phase 1、Phase 3）
- 作用：为用户提供快速定位，便于回顾与推进
- 更新时机：每次开始新阶段或完成阶段后更新

章节来源
- [task_plan.md](file://templates/task_plan.md#L16-L21)
- [quickstart.md](file://docs/quickstart.md#L27-L48)

### 阶段（Phases）与状态转换
- 规划原则：
  - 将任务拆分为 3–7 个逻辑阶段，每个阶段应具备可完成性
  - 每个阶段包含若干子任务清单与状态标记
- 状态值：
  - pending：尚未开始
  - in_progress：正在进行
  - complete：已完成
- 转换逻辑：完成阶段后，将状态从 pending → in_progress → complete；同时勾选对应子任务

```mermaid
flowchart TD
Start(["进入阶段"]) --> Pending{"状态为 pending？"}
Pending --> |是| SetInProgress["设置为 in_progress"]
Pending --> |否| Proceed["继续处理"]
SetInProgress --> Work["执行阶段子任务"]
Work --> CompleteCheck{"是否完成？"}
CompleteCheck --> |否| Proceed
CompleteCheck --> |是| SetComplete["设置为 complete"]
SetComplete --> UpdateProgress["更新 progress.md 与 task_plan.md"]
UpdateProgress --> NextPhase["进入下一阶段"]
```

图表来源
- [task_plan.md](file://templates/task_plan.md#L23-L84)
- [quickstart.md](file://docs/quickstart.md#L51-L76)

章节来源
- [task_plan.md](file://templates/task_plan.md#L23-L84)
- [workflow.md](file://docs/workflow.md#L137-L149)

### 关键问题（Key Questions）
- 作用：引导研究与决策，贯穿任务全过程
- 使用建议：在遇到不确定性时，先列出问题，再逐步回答并记录答案
- 与“技术决策”配合：关键问题的答案通常转化为“技术决策”的依据

章节来源
- [task_plan.md](file://templates/task_plan.md#L86-L96)
- [examples/README.md](file://examples/README.md#L62-L76)

### 技术决策（Decisions Made）
- 表格格式：两列分别为“决策”和“理由”
- 更新时机：做出重大技术选择（如技术栈、数据存储格式、接口风格）时立即记录
- 价值：防止遗忘，便于复盘与交接

章节来源
- [task_plan.md](file://templates/task_plan.md#L97-L108)
- [examples/README.md](file://examples/README.md#L223-L239)

### 错误追踪（Errors Encountered）
- 记录要素：错误类型、尝试次数、解决方法
- 更新时机：错误发生即刻记录，无论是否快速修复
- 价值：避免重复失败，形成可追溯的学习路径

```mermaid
sequenceDiagram
participant U as "用户"
participant TP as "task_plan.md"
participant PG as "progress.md"
participant S as "脚本/钩子"
U->>TP : 发生错误
TP->>TP : 记录错误类型、尝试次数、解决方法
U->>PG : 记录时间戳、错误详情、解决方法
S-->>U : 提醒“记录错误”并“不要重复失败”
```

图表来源
- [workflow.md](file://docs/workflow.md#L150-L158)
- [quickstart.md](file://docs/quickstart.md#L146-L155)

章节来源
- [task_plan.md](file://templates/task_plan.md#L109-L121)
- [workflow.md](file://docs/workflow.md#L150-L158)
- [quickstart.md](file://docs/quickstart.md#L146-L155)

### 备注（Notes）
- 重申规则：更新阶段状态、在重大决策前重读计划、记录所有错误、不重复失败
- 作用：作为“行动清单”与“注意力管理”提示

章节来源
- [task_plan.md](file://templates/task_plan.md#L122-L133)

## 依赖关系分析
task_plan.md 与系统其他组件的耦合关系如下：
- 初始化脚本：自动生成 task_plan.md、findings.md、progress.md 的基础模板
- 完成检查脚本：统计 task_plan.md 中各阶段状态，判断任务是否完成
- 钩子系统：PreToolUse 自动读取 task_plan.md，PostToolUse 提醒更新状态，Stop 钩子阻止未完成任务停止

```mermaid
graph TB
TP["task_plan.md"] --> PRE["PreToolUse 钩子"]
TP --> POST["PostToolUse 钩子"]
TP --> STOP["Stop 钩子"]
INIT["init-session.sh"] --> TP
INIT --> FD["findings.md"]
INIT --> PG["progress.md"]
CHECK["check-complete.sh"] --> STOP
```

图表来源
- [init-session.sh](file://scripts/init-session.sh#L1-L121)
- [check-complete.sh](file://scripts/check-complete.sh#L1-L45)
- [workflow.md](file://docs/workflow.md#L117-L125)

章节来源
- [README.md](file://README.md#L104-L118)
- [workflow.md](file://docs/workflow.md#L117-L125)

## 性能考量
- 上下文工程原则：将“重要信息写入磁盘而非塞满上下文”，降低 KV-cache 失效风险
- 注意力操控：通过反复重读 task_plan.md 将全局计划推入模型最近注意力窗口
- 错误持久化：保留“错误路径”有助于减少重复失败，提升整体效率

章节来源
- [reference.md](file://planning-with-files/reference.md#L27-L54)
- [reference.md](file://planning-with-files/reference.md#L56-L64)

## 故障排查指南
- 未创建 task_plan.md 即开始工作
  - 现象：无法进行“重读计划”与“阶段状态更新”
  - 解决：使用初始化脚本生成三文件模板，优先填写 Goal
- 忘记更新 findings.md 导致信息丢失
  - 现象：视觉/浏览器操作后未记录，导致后续决策缺乏依据
  - 解决：遵循“每两次浏览/搜索后必须更新 findings.md”
- 未记录错误导致重复失败
  - 现象：同一错误反复出现
  - 解决：错误发生即刻记录于 task_plan.md 与 progress.md，并注明尝试次数与解决方法
- 任务提前停止
  - 现象：Stop 钩子阻止停止
  - 解决：使用完成检查脚本或钩子确认所有阶段状态均为 complete

章节来源
- [quickstart.md](file://docs/quickstart.md#L146-L155)
- [workflow.md](file://docs/workflow.md#L150-L158)
- [check-complete.sh](file://scripts/check-complete.sh#L1-L45)

## 结论
task_plan.md 通过结构化的目标、阶段与状态管理，结合关键问题与技术决策的记录，以及错误追踪与日志管理，实现了任务的“持久化记忆与进度可视化”。配合初始化脚本、钩子与完成检查脚本，该模式能够在多轮工具调用中保持注意力稳定、减少重复失败，并最终高质量交付成果。

## 附录

### 使用场景示例
- 复杂任务启动：先创建 task_plan.md，明确 Goal 与初始 Current Phase，再逐步推进各阶段
- 研究型任务：在 Phase 1 中收集需求与约束，在 Phase 2 中制定技术方案，随后在 Phase 3–5 中实施、验证与交付
- 多轮迭代：每次完成阶段后更新 task_plan.md 与 progress.md，必要时重读 task_plan.md 以刷新注意力

章节来源
- [examples/README.md](file://examples/README.md#L5-L81)
- [examples/README.md](file://examples/README.md#L171-L239)
- [examples/README.md](file://examples/README.md#L353-L495)
- [examples/README.md](file://examples/README.md#L499-L569)

### 最佳实践建议
- 先创建 task_plan.md 再开始任何工作
- 每完成一个阶段即刻更新 task_plan.md 状态与 progress.md 日志
- 每两次浏览/搜索后更新 findings.md
- 所有错误均需记录，即使快速修复
- 不重复失败：记录失败与尝试次数，改变策略后再试

章节来源
- [README.md](file://README.md#L158-L164)
- [quickstart.md](file://docs/quickstart.md#L110-L142)
- [workflow.md](file://docs/workflow.md#L126-L158)