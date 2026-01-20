# 钩子系统 API

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [workflow.md](file://docs/workflow.md)
- [troubleshooting.md](file://docs/troubleshooting.md)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py)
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
本文件为“钩子系统”的完整 API 参考，聚焦于三类钩子：PreToolUse、PostToolUse、Stop。内容涵盖触发条件、执行时机、行为规范；matcher 正则匹配规则与工具调用识别机制；command 执行的环境变量、工作目录与输出处理；钩子链式执行顺序、失败处理与回滚机制；以及最佳实践、性能考虑与调试方法。文中所有技术细节均基于仓库中的文档与脚本进行归纳总结。

## 项目结构
该仓库围绕“规划型文件”工作流组织，包含根级模板与脚本、技能（Skill）与插件（Plugin）两套实现，以及多 IDE 的集成文档。钩子系统主要通过文档与脚本体现其行为与交互。

```mermaid
graph TB
A["README.md<br/>项目概览与版本信息"] --> B["docs/workflow.md<br/>工作流与钩子交互图"]
B --> C["docs/troubleshooting.md<br/>钩子相关问题与排障"]
B --> D["skills/planning-with-files/scripts/session-catchup.py<br/>会话补全脚本技能"]
B --> E["planning-with-files/scripts/session-catchup.py<br/>会话补全脚本插件"]
```

图表来源
- [README.md](file://README.md#L1-L277)
- [workflow.md](file://docs/workflow.md#L1-L210)
- [troubleshooting.md](file://docs/troubleshooting.md#L1-L241)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L1-L209)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L1-L209)

章节来源
- [README.md](file://README.md#L1-L277)
- [workflow.md](file://docs/workflow.md#L1-L210)

## 核心组件
- 钩子类型与职责
  - PreToolUse：在 Write/Edit/Bash 等写入/编辑/命令执行前触发，读取 task_plan.md 以刷新注意力窗口中的目标与阶段状态。
  - PostToolUse：在 Write/Edit 成功后触发，提醒用户在阶段完成后更新 task_plan.md。
  - Stop：在尝试停止时触发，校验 task_plan.md 中所有阶段是否完成，决定是否允许结束任务。
- 匹配器（matcher）正则
  - PostToolUse 的 matcher 限定为 “Write|Edit”，仅对写入/编辑工具调用生效。
- 工具调用识别机制
  - 基于工具名称（如 Write、Edit、Bash）与输入参数（如 file_path）进行识别与过滤。
- 执行环境与输出
  - 脚本在 Claude 存储路径下扫描历史会话，解析 JSONL 会话日志，提取用户与助手消息、工具使用记录，并输出“未同步上下文”报告。
- 链式执行与失败处理
  - 文档明确钩子的触发时机与依赖文件（task_plan.md、findings.md、progress.md），强调阶段完成检查与错误记录流程，作为钩子链式执行的前置条件与回滚依据。

章节来源
- [workflow.md](file://docs/workflow.md#L115-L125)
- [troubleshooting.md](file://docs/troubleshooting.md#L144-L153)

## 架构总览
下图展示了钩子系统在工作流中的位置与交互关系，包括 PreToolUse、PostToolUse、Stop 三类钩子与三个规划文件之间的协作。

```mermaid
graph TB
subgraph "工作流"
S["开始任务"] --> P1["创建 task_plan.md / findings.md / progress.md"]
P1 --> L["工作循环迭代"]
L --> H1["PreToolUse 钩子<br/>读取 task_plan.md 刷新注意力"]
H1 --> T["执行工具调用Write/Edit/Bash"]
T --> H2["PostToolUse 钩子<br/>提醒更新 task_plan.md若阶段完成"]
H2 --> R["2-动作规则：每两次浏览/搜索后更新 findings.md"]
R --> U["阶段完成后更新 task_plan.md 与 progress.md"]
U --> E["错误发生时记录到 task_plan.md 与 progress.md"]
E --> J{"是否还有工作？"}
J --> |是| L
J --> |否| ST["Stop 钩子<br/>校验所有阶段完成"]
ST --> Z["交付文件并结束"]
end
```

图表来源
- [workflow.md](file://docs/workflow.md#L7-L111)

章节来源
- [workflow.md](file://docs/workflow.md#L7-L111)

## 详细组件分析

### PreToolUse 钩子 API
- 触发条件
  - 在每次 Write/Edit/Bash 工具调用前触发。
- 执行时机
  - 由系统在工具调用前自动触发，确保注意力窗口中包含最新的任务计划与阶段状态。
- 行为规范
  - 读取 task_plan.md 以刷新目标与当前阶段，避免“中间遗忘”导致的目标漂移。
  - 若 task_plan.md 不存在，钩子静默成功（设计如此）。
- 失败处理
  - 文件缺失或解析异常时，钩子不中断流程，但可能影响注意力刷新效果。
- 与文件的关系
  - 依赖 task_plan.md 的存在与正确格式（YAML 前言等）。

章节来源
- [workflow.md](file://docs/workflow.md#L117-L124)
- [troubleshooting.md](file://docs/troubleshooting.md#L120-L122)

### PostToolUse 钩子 API
- 触发条件
  - 仅在成功的 Write/Edit 工具调用后触发。
- 执行时机
  - 工具调用完成后，系统自动触发，用于提醒用户在阶段完成后更新 task_plan.md。
- 行为规范
  - 提醒更新 task_plan.md 的阶段状态（例如从 in_progress 切换至 complete）。
  - 匹配器限定为 “Write|Edit”，仅对写入/编辑操作生效。
- 失败处理
  - 若工具调用失败或非 Write/Edit 操作，则不会触发。
- 与文件的关系
  - 依赖 task_plan.md 的阶段状态更新与进度记录。

章节来源
- [workflow.md](file://docs/workflow.md#L117-L124)
- [troubleshooting.md](file://docs/troubleshooting.md#L144-L153)

### Stop 钩子 API
- 触发条件
  - 当系统尝试停止任务时触发。
- 执行时机
  - 在用户请求停止或系统判定可停止时，优先进行阶段完整性检查。
- 行为规范
  - 校验 task_plan.md 中所有阶段的状态是否为 complete。
  - 若存在未完成阶段，阻止停止并提示手动覆盖或修复状态。
- 失败处理
  - 允许用户通过显式语句覆盖完成性检查，以满足实际需求。
- 与文件的关系
  - 依赖 task_plan.md 的阶段状态与完成标记。

章节来源
- [workflow.md](file://docs/workflow.md#L117-L124)
- [troubleshooting.md](file://docs/troubleshooting.md#L180-L194)

### 匹配器（matcher）与工具调用识别
- 匹配器正则
  - PostToolUse 使用 “Write|Edit”，仅匹配写入/编辑工具调用。
- 工具调用识别机制
  - 解析会话日志中的工具使用项，识别工具名称与输入参数（如 file_path）。
  - 对 Write/Edit 类工具，进一步检查目标文件是否为规划文件（task_plan.md、progress.md、findings.md）。
- 会话扫描与消息提取
  - 脚本在 Claude 存储路径下按时间倒序扫描会话文件，定位最后一次规划文件更新点。
  - 提取该点之后的所有用户与助手消息，过滤系统/命令元消息，输出“未同步上下文”摘要。

章节来源
- [troubleshooting.md](file://docs/troubleshooting.md#L144-L153)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L51-L77)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L80-L138)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L51-L77)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L80-L138)

### command 执行的环境变量、工作目录与输出处理
- 工作目录
  - 技能脚本通过项目路径参数确定目标工作目录；若未指定，使用当前工作目录。
- 环境变量
  - 脚本在 Python 环境中运行，依赖标准库与系统路径；未显式设置额外环境变量。
- 输出处理
  - 输出“会话补全检测到”的报告，包含最后规划文件更新位置、涉及的会话数量与未同步消息数，并给出推荐操作清单。

章节来源
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L141-L205)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L141-L205)

### 钩子链式执行顺序、失败处理与回滚机制
- 执行顺序
  1) PreToolUse：在工具调用前读取 task_plan.md。
  2) 工具调用：Write/Edit/Bash。
  3) PostToolUse：在成功写入/编辑后提醒更新 task_plan.md。
  4) Stop：在停止前校验所有阶段完成。
- 失败处理
  - PreToolUse：文件缺失或解析异常时静默成功，不影响后续流程。
  - PostToolUse：仅在成功 Write/Edit 后触发；失败或非匹配工具不触发。
  - Stop：若阶段未完成，阻止停止并允许手动覆盖。
- 回滚机制
  - 错误发生时，记录到 task_plan.md 与 progress.md，避免重复失败；必要时通过覆盖完成性检查强制停止。

章节来源
- [workflow.md](file://docs/workflow.md#L117-L125)
- [troubleshooting.md](file://docs/troubleshooting.md#L120-L122)
- [troubleshooting.md](file://docs/troubleshooting.md#L144-L153)
- [troubleshooting.md](file://docs/troubleshooting.md#L180-L194)

## 依赖关系分析
- 钩子系统依赖于三个核心文件：
  - task_plan.md：阶段与目标状态，驱动 PreToolUse 与 Stop。
  - findings.md：研究发现与决策，驱动 2-动作规则。
  - progress.md：会话日志与错误记录，辅助 PostToolUse 与 Stop。
- 会话补全脚本依赖 Claude 的会话存储结构（JSONL 日志文件），通过解析工具使用与文本内容，定位最后一次规划文件更新点并输出未同步上下文。

```mermaid
graph TB
TP["task_plan.md"] --> PTU["PreToolUse 钩子"]
TP --> PST["Stop 钩子"]
FD["findings.md"] --> R2["2-动作规则"]
PR["progress.md"] --> PST
PR --> PTU
SC1["skills/.../scripts/session-catchup.py"] --> TP
SC1 --> FD
SC1 --> PR
SC2["planning-with-files/.../scripts/session-catchup.py"] --> TP
SC2 --> FD
SC2 --> PR
```

图表来源
- [workflow.md](file://docs/workflow.md#L161-L188)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L1-L209)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L1-L209)

章节来源
- [workflow.md](file://docs/workflow.md#L161-L188)
- [session-catchup.py（技能脚本）](file://skills/planning-with-files/scripts/session-catchup.py#L1-L209)
- [session-catchup.py（插件脚本）](file://planning-with-files/scripts/session-catchup.py#L1-L209)

## 性能考量
- 钩子触发频率
  - PreToolUse 在每次工具调用前触发，PostToolUse 仅在成功 Write/Edit 后触发，Stop 仅在停止尝试时触发。整体开销可控。
- 会话扫描复杂度
  - 会话文件按时间倒序扫描，定位最后一次规划文件更新点；随后提取该点之后的消息列表。整体为线性扫描与过滤，适合中小规模会话数据。
- 缓存与重载
  - 插件/技能文件缓存可能导致模板未更新的问题，建议清理缓存或重新安装以避免不必要的 IO 与解析开销。

章节来源
- [troubleshooting.md](file://docs/troubleshooting.md#L7-L37)

## 故障排查指南
- 钩子未触发
  - 检查 Claude Code 版本是否满足要求（v2.1.0+）。
  - 确认技能已正确安装，且 task_plan.md 存在。
  - 使用调试模式查看加载错误。
- SessionStart 钩子未显示消息
  - 仅在新会话首次启动时触发；若会话已存在，请重启 Claude Code。
- PostToolUse 钩子未运行
  - 仅在成功的 Write/Edit 后触发；确认 matcher 为 “Write|Edit”。
- Stop 钩子阻止停止
  - 检查 task_plan.md 是否全部标记为 complete；必要时使用覆盖语句手动停止。
- 模板未找到或缓存问题
  - 清理缓存或执行重新安装；确保 YAML 前言格式正确（缩进使用空格，首行精确为分隔符）。

章节来源
- [troubleshooting.md](file://docs/troubleshooting.md#L99-L241)

## 结论
钩子系统通过 PreToolUse、PostToolUse、Stop 三类钩子，将“文件即记忆”的理念嵌入到工具调用前后与任务终止阶段。结合 task_plan.md、findings.md、progress.md 的协同，形成稳定的注意力刷新、阶段推进与完成性校验机制。匹配器与会话扫描脚本进一步增强了自动化与可追溯性。遵循本文的最佳实践与排障建议，可在多 IDE 环境中稳定使用该钩子体系。

## 附录

### 钩子配置与使用示例（步骤化）
- 启动任务
  - 创建 task_plan.md、findings.md、progress.md。
- 开始工作循环
  - PreToolUse 自动读取 task_plan.md，刷新注意力。
  - 执行工具调用（Write/Edit/Bash）。
  - PostToolUse 在成功写入/编辑后提醒更新 task_plan.md。
- 2-动作规则
  - 每两次浏览/搜索后更新 findings.md。
- 阶段完成
  - 更新 task_plan.md 的阶段状态与复选框。
  - 更新 progress.md 记录动作与错误。
- 错误处理
  - 在 task_plan.md 与 progress.md 记录错误与解决方案。
- 结束任务
  - Stop 钩子校验所有阶段完成；如未完成，可通过覆盖语句停止。

章节来源
- [workflow.md](file://docs/workflow.md#L115-L158)