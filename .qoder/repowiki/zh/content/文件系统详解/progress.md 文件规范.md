# progress.md 文件规范

<cite>
**本文引用的文件**
- [progress.md](file://templates/progress.md)
- [progress.md](file://planning-with-files/templates/progress.md)
- [task_plan.md](file://templates/task_plan.md)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [findings.md](file://templates/findings.md)
- [findings.md](file://planning-with-files/templates/findings.md)
- [session-catchup.py](file://scripts/session-catchup.py)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py)
- [README.md](file://README.md)
- [workflow.md](file://docs/workflow.md)
- [quickstart.md](file://docs/quickstart.md)
- [examples/README.md](file://examples/README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 progress.md 的技术规范文档，系统阐述其在“三文件规划模式”中的核心作用：作为会话日志与测试结果追踪工具，记录工作过程中的关键事件、测试执行结果与问题排查过程，并与 task_plan.md 形成进度同步机制。文档涵盖文件结构要素（会话日志记录格式、测试结果追踪标准、错误日志管理）、时间戳与状态标记规范、与 task_plan.md 的联动方式、阶段性成果记录与最终交付物管理，以及实际使用示例、日志分析技巧与性能监控最佳实践。

## 项目结构
- 模板层：根目录与插件技能目录均提供统一的模板文件，确保跨 IDE 与环境一致性。
- 工作流层：通过 hooks 与脚本驱动自动化的上下文恢复与进度检查。
- 示例层：提供完整的任务演进示例，展示三文件协同的工作流。

```mermaid
graph TB
subgraph "模板与文档"
T1["templates/progress.md"]
T2["planning-with-files/templates/progress.md"]
D1["docs/workflow.md"]
D2["docs/quickstart.md"]
E1["examples/README.md"]
end
subgraph "脚本与恢复"
S1["scripts/session-catchup.py"]
S2["skills/planning-with-files/scripts/session-catchup.py"]
end
subgraph "配套文件"
P1["task_plan.md"]
F1["findings.md"]
end
T1 --> P1
T2 --> P1
D1 --> P1
D2 --> P1
E1 --> P1
S1 --> P1
S2 --> P1
P1 --> F1
```

图表来源
- [progress.md](file://templates/progress.md#L1-L115)
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [workflow.md](file://docs/workflow.md#L1-L210)
- [quickstart.md](file://docs/quickstart.md#L1-L163)
- [examples/README.md](file://examples/README.md#L1-L636)
- [session-catchup.py](file://scripts/session-catchup.py#L1-L279)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py#L1-L209)

章节来源
- [README.md](file://README.md#L165-L208)
- [workflow.md](file://docs/workflow.md#L1-L210)

## 核心组件
- 会话日志区：按阶段记录动作、文件变更与开始/完成时间戳，支持“已完成”阶段的结束时间标注。
- 测试结果追踪表：记录测试用例、输入、期望输出、实际输出与状态，便于回归验证。
- 错误日志区：记录错误发生时间、错误类型、尝试次数与解决措施，强调“记录所有错误”的原则。
- 5-Question Reboot Check：用于快速校验上下文完整性，确保可从任意断点高效恢复。

章节来源
- [progress.md](file://templates/progress.md#L8-L115)
- [progress.md](file://planning-with-files/templates/progress.md#L8-L115)

## 架构总览
progress.md 与 task_plan.md、findings.md 协同工作，形成“目标—计划—知识—执行”的闭环。hooks 在写入前读取 task_plan.md 刷新注意力，在写入后提醒更新状态；脚本在会话恢复时扫描上次规划文件更新点，提取未同步上下文。

```mermaid
sequenceDiagram
participant U as "用户"
participant A as "AI助手"
participant TP as "task_plan.md"
participant PR as "progress.md"
participant FD as "findings.md"
participant SC as "session-catchup.py"
U->>A : 启动复杂任务
A->>TP : 创建并填充目标/阶段
A->>FD : 记录研究发现与决策
A->>PR : 记录会话与测试结果
A->>TP : 写入前读取以刷新注意力
A->>TP : 写入后提醒更新状态
U->>SC : 触发会话恢复
SC->>SC : 扫描上次规划文件更新
SC->>U : 输出未同步上下文摘要
U->>TP : 阅读并同步规划文件
U->>PR : 阅读并同步进度日志
U->>FD : 阅读并同步知识库
```

图表来源
- [workflow.md](file://docs/workflow.md#L115-L158)
- [session-catchup.py](file://scripts/session-catchup.py#L182-L279)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py#L141-L209)

章节来源
- [workflow.md](file://docs/workflow.md#L115-L158)
- [quickstart.md](file://docs/quickstart.md#L79-L106)

## 详细组件分析

### 会话日志记录格式
- 会话标题：记录工作日期，便于跨时间窗口定位。
- 阶段划分：每个阶段包含：
  - 状态标记：pending/in_progress/complete，与 task_plan.md 对齐。
  - 开始时间：记录阶段启动时刻。
  - 完成时间（可选）：记录阶段结束时刻。
  - 动作清单：具体执行的操作条目。
  - 文件变更清单：记录创建或修改的文件及其状态。
- 更新时机：完成阶段或遇到错误时即时更新，保持“所见即所得”的可追溯性。

```mermaid
flowchart TD
Start(["进入新阶段"]) --> Init["初始化阶段条目<br/>设置状态为 in_progress"]
Init --> RecordStart["记录开始时间戳"]
RecordStart --> Work["执行具体操作"]
Work --> EncounterError{"是否发生错误？"}
EncounterError --> |是| LogError["在 progress.md 错误日志中记录<br/>含时间戳与尝试次数"]
EncounterError --> |否| Proceed["继续推进"]
LogError --> Proceed
Proceed --> CompletePhase{"阶段是否完成？"}
CompletePhase --> |否| Work
CompletePhase --> |是| RecordEnd["记录结束时间戳"]
RecordEnd --> UpdatePlan["同步更新 task_plan.md 状态"]
UpdatePlan --> Done(["阶段总结完成"])
```

图表来源
- [progress.md](file://templates/progress.md#L15-L56)
- [task_plan.md](file://templates/task_plan.md#L30-L84)

章节来源
- [progress.md](file://templates/progress.md#L8-L56)
- [task_plan.md](file://templates/task_plan.md#L30-L84)

### 测试结果追踪标准
- 表头字段：Test、Input、Expected、Actual、Status。
- 填写要求：
  - Test：测试名称或场景描述。
  - Input：触发测试的命令或参数。
  - Expected：预期行为或输出。
  - Actual：实际行为或输出。
  - Status：如“✓”表示通过，“Fixed”表示已修复，“Failed”表示失败等。
- 使用时机：在 Phase 4（Testing & Verification）期间持续更新，确保可回溯与回归验证。

```mermaid
flowchart TD
EnterPhase["进入测试阶段"] --> PlanTests["设计测试用例"]
PlanTests --> ExecTests["执行测试并记录"]
ExecTests --> Compare{"实际与期望一致？"}
Compare --> |是| MarkPass["标记为通过"]
Compare --> |否| Investigate["定位问题并修复"]
Investigate --> ReTest["重新测试"]
ReTest --> Compare
MarkPass --> UpdateTable["更新测试结果表"]
UpdateTable --> Done(["测试阶段总结"])
```

图表来源
- [progress.md](file://templates/progress.md#L58-L70)
- [task_plan.md](file://templates/task_plan.md#L66-L74)

章节来源
- [progress.md](file://templates/progress.md#L58-L70)
- [task_plan.md](file://templates/task_plan.md#L66-L74)

### 错误日志管理系统
- 表头字段：Timestamp、Error、Attempt、Resolution。
- 记录原则：
  - 发生即记：无论是否立即修复，均需记录。
  - 时间戳：精确到分钟级，便于复盘与关联。
  - 尝试次数：从 1 开始递增，避免重复失败。
  - 解决措施：简明扼要地描述修复步骤与依据。
- 与 task_plan.md 的协同：同时在 task_plan.md 的“Errors Encountered”表格中登记，形成双轨记录，便于交叉验证。

```mermaid
flowchart TD
ErrorOccur["错误发生"] --> Capture["在 progress.md 错误日志中记录<br/>含时间戳与尝试次数"]
Capture --> Analyze["分析错误原因与影响范围"]
Analyze --> Fix["制定并实施修复方案"]
Fix --> Verify["验证修复有效性"]
Verify --> UpdatePlan["在 task_plan.md 中补充登记"]
UpdatePlan --> Close["关闭错误记录并归档"]
```

图表来源
- [progress.md](file://templates/progress.md#L71-L83)
- [task_plan.md](file://templates/task_plan.md#L109-L120)

章节来源
- [progress.md](file://templates/progress.md#L71-L83)
- [task_plan.md](file://templates/task_plan.md#L109-L120)

### 时间戳与状态标记规范
- 时间戳格式：建议采用“YYYY-MM-DD HH:MM”以便排序与检索。
- 状态标记：仅允许使用“pending/in_progress/complete”，并与 task_plan.md 保持一致。
- 结束时间：仅在阶段完成后填写，避免提前占用信息空间。

章节来源
- [progress.md](file://templates/progress.md#L21-L26)
- [task_plan.md](file://templates/task_plan.md#L39-L44)

### 与 task_plan.md 的进度同步机制
- 阶段状态同步：完成阶段后，task_plan.md 与 progress.md 的状态应一致更新。
- 阶段标题同步：progress.md 的阶段标题应与 task_plan.md 的当前阶段保持语义一致。
- 错误与决策同步：task_plan.md 的“Errors Encountered”与“Decisions Made”应与 progress.md 的错误日志与动作清单相互印证。

章节来源
- [workflow.md](file://docs/workflow.md#L137-L148)
- [quickstart.md](file://docs/quickstart.md#L55-L75)

### 阶段性成果记录与最终交付物管理
- 阶段性成果：每阶段的动作清单与文件变更清单构成阶段性交付物，便于评审与回溯。
- 最终交付物：任务完成后，三文件共同构成完整交付档案，包括目标、计划、知识、执行与验证全过程。

章节来源
- [examples/README.md](file://examples/README.md#L573-L594)

## 依赖关系分析
- 与 task_plan.md 的耦合：状态值与阶段标题强耦合，确保进度一致性。
- 与 findings.md 的协作：研究发现与技术决策沉淀于 findings.md，为 progress.md 的动作提供背景与依据。
- 与脚本的集成：session-catchup.py 通过扫描规划文件更新点，辅助恢复未同步上下文，间接提升 progress.md 的可恢复性。

```mermaid
graph LR
TP["task_plan.md"] --> PR["progress.md"]
FD["findings.md"] --> PR
SC1["scripts/session-catchup.py"] --> PR
SC2["skills/planning-with-files/scripts/session-catchup.py"] --> PR
```

图表来源
- [progress.md](file://templates/progress.md#L1-L115)
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [findings.md](file://templates/findings.md#L1-L96)
- [session-catchup.py](file://scripts/session-catchup.py#L1-L279)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py#L1-L209)

章节来源
- [workflow.md](file://docs/workflow.md#L161-L188)
- [README.md](file://README.md#L158-L164)

## 性能考虑
- 日志粒度：优先记录关键事件而非冗余细节，减少文件体积与解析成本。
- 时间戳精度：统一采用“YYYY-MM-DD HH:MM”，便于批量处理与可视化。
- 表格维护：定期清理过期或重复项，保持表格简洁高效。
- 自动化集成：利用 hooks 与脚本减少手工更新频率，降低认知负担与出错概率。

## 故障排除指南
- 会话恢复：若上下文被清空，运行 session-catchup.py 获取未同步上下文摘要，结合三文件进行同步。
- 错误重复：若同一错误反复出现，检查 progress.md 与 task_plan.md 的错误登记是否完整，确认尝试次数与解决措施是否明确。
- 进度不一致：当 task_plan.md 与 progress.md 状态不一致时，以 task_plan.md 为准进行对齐。

章节来源
- [session-catchup.py](file://scripts/session-catchup.py#L182-L279)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py#L141-L209)
- [quickstart.md](file://docs/quickstart.md#L146-L155)

## 结论
progress.md 作为会话日志与测试结果追踪的核心载体，通过标准化的结构与严格的更新机制，确保复杂任务的可追踪性、可恢复性与可交付性。配合 task_plan.md 的阶段控制与 findings.md 的知识沉淀，以及 hooks 与脚本的自动化支持，形成高效稳定的“三文件规划模式”。

## 附录

### 实际使用示例
- 示例任务：构建命令行 Todo 应用，涵盖需求发现、规划、实现、测试与交付全过程。
- 关键要点：在每个阶段完成后，同步更新 task_plan.md 与 progress.md；测试结果与错误日志及时录入；遵循“2-Action Rule”更新 findings.md。

章节来源
- [examples/README.md](file://examples/README.md#L5-L636)

### 日志分析技巧
- 时间线梳理：按时间戳串联动作与测试，识别瓶颈与重复工作。
- 错误聚类：统计错误类型与尝试次数，定位高频问题与薄弱环节。
- 成果审计：基于文件变更清单核对阶段性交付物，确保覆盖全部需求。

### 性能监控最佳实践
- 周期性回顾：每周/每阶段末对 progress.md 进行回顾，提炼改进点。
- 自动化检查：结合脚本与 hooks，确保每次写入后及时更新状态与日志。
- 可视化辅助：将关键指标（阶段完成率、错误密度、测试通过率）映射到进度表，便于趋势观察。