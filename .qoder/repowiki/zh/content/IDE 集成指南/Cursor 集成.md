# Cursor 集成

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [docs/cursor.md](file://docs/cursor.md)
- [docs/installation.md](file://docs/installation.md)
- [docs/quickstart.md](file://docs/quickstart.md)
- [docs/workflow.md](file://docs/workflow.md)
- [docs/troubleshooting.md](file://docs/troubleshooting.md)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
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
本指南面向在 Cursor IDE 中使用“以文件为中心的规划”（Planning with Files）工作流的用户。该工作流源自 Manus AI 的上下文工程实践，通过持久化的 Markdown 文件作为“磁盘上的工作记忆”，在复杂任务中保持目标、进度与知识的可追溯性。本指南将详细说明 Cursor 规则系统的配置方法、AI 助手设置步骤、如何启用与配置 Planning with Files 技能、规则文件的编写格式与配置项说明，并提供 Cursor 特有功能特性与使用技巧。同时，我们将对比 Cursor 与 Claude Code 插件系统在钩子支持方面的差异及各自优缺点，最后给出故障排除与性能优化建议。

## 项目结构
该项目为多 IDE 兼容的技能包，包含统一的模板、脚本与文档，以及针对不同 IDE 的规则与安装方式。在 Cursor 中，核心是将规则文件放置于项目根目录的 .cursor/rules/ 下，使 Cursor 在打开项目时自动加载规则内容。

```mermaid
graph TB
A["项目根目录"] --> B[".cursor/"]
B --> C["rules/"]
C --> D["planning-with-files.mdc"]
A --> E["task_plan.md"]
A --> F["findings.md"]
A --> G["progress.md"]
A --> H["scripts/"]
H --> I["init-session.sh"]
H --> J["check-complete.sh"]
A --> K["templates/"]
K --> L["task_plan.md 模板"]
K --> M["findings.md 模板"]
K --> N["progress.md 模板"]
```

图表来源
- [docs/cursor.md](file://docs/cursor.md#L83-L94)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L10)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L10)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L10)

章节来源
- [README.md](file://README.md#L165-L208)
- [docs/cursor.md](file://docs/cursor.md#L83-L94)

## 核心组件
- 规则文件：位于 .cursor/rules/planning-with-files.mdc，包含规划原则、决策矩阵、错误处理协议等，供 Cursor 自动加载。
- 三文件规划模式：task_plan.md（阶段与进度）、findings.md（研究与发现）、progress.md（会话日志与测试结果）。
- 脚本工具：init-session.sh 初始化三文件；check-complete.sh 校验阶段完成状态。
- 模板：提供标准结构与提示，便于快速开始。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L79-L111)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 架构总览
下图展示了 Cursor 中的“以文件为中心的规划”工作流：用户在 Cursor 中打开项目后，规则文件自动生效；随后通过模板初始化三文件；在工作过程中持续更新文件；当需要验证完成状态时，调用脚本进行检查。

```mermaid
sequenceDiagram
participant U as "用户"
participant C as "Cursor"
participant R as ".cursor/rules/planning-with-files.mdc"
participant T as "模板/脚本"
participant F as "task_plan.md"
participant D as "findings.md"
participant P as "progress.md"
U->>C : 打开项目
C->>R : 加载规则
U->>T : 使用 init-session.sh 初始化
T-->>U : 生成 task_plan.md / findings.md / progress.md
U->>F : 更新阶段与目标
U->>D : 记录研究与发现
U->>P : 记录动作与测试结果
U->>T : 运行 check-complete.sh
T-->>U : 返回完成状态
```

图表来源
- [docs/cursor.md](file://docs/cursor.md#L96-L98)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 详细组件分析

### Cursor 规则系统配置
- 安装方式一：复制 .cursor 目录到项目根目录，确保 .cursor/rules/planning-with-files.mdc 存在。
- 安装方式二：手动创建 .cursor/rules/planning-with-files.mdc 并粘贴规则内容。
- 激活机制：Cursor 在打开项目时自动从 .cursor/rules/ 加载规则，无需额外命令或插件。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L7-L20)
- [docs/cursor.md](file://docs/cursor.md#L96-L98)

### AI 助手设置步骤
- 在 Cursor 中打开项目后，规则文件即刻生效。
- 建议在项目中固定打开 task_plan.md，以便随时重读计划。
- 对于复杂任务，明确提示“使用 Planning with Files 模式”，并先创建三文件。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L114-L127)

### 启用与配置 Planning with Files 技能（Cursor）
- Cursor 不支持 Claude Code 的钩子（SessionStart、PreToolUse、PostToolUse、Stop），需手动遵循流程。
- 手动工作流包括：先创建三文件、周期性重读计划、阶段完成后更新文件、结束前手动验证完成状态。
- 可将规则添加至项目 .cursorrules 文件以增强一致性。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L44-L76)
- [docs/cursor.md](file://docs/cursor.md#L118-L119)

### 规则文件编写格式与配置选项
- 文件位置：.cursor/rules/planning-with-files.mdc
- 内容结构：包含规划原则、决策矩阵、错误处理协议、读写决策矩阵、5 问重启测试等。
- 配置要点：强调“先建计划再执行”“每两步记录发现”“更新后提醒完成状态”“记录所有错误”。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L79-L111)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L105-L176)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L94-L164)

### 三文件模板与用途
- task_plan.md：阶段、进度、决策与错误记录，用于重读与验证。
- findings.md：研究发现、技术决策、资源链接与视觉信息转录。
- progress.md：会话日志、测试结果与错误时间戳，便于回溯与复盘。

章节来源
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)

### 脚本工具与自动化
- init-session.sh：一键初始化三文件，填充基础结构与占位符。
- check-complete.sh：统计 task_plan.md 中阶段状态，判断是否全部完成。

章节来源
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

### Cursor 特有功能特性与使用技巧
- 固定打开 task_plan.md，便于随时重读。
- 将规则加入 .cursorrules，提升团队一致性。
- 明确提示“使用 Planning with Files 模式”，避免自动检测失败。
- 结束前手动验证完成状态，弥补无 Stop 钩子的不足。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L114-L127)

### 与 Claude Code 插件系统的差异与优缺点
- 钩子支持：Claude Code 支持 SessionStart、PreToolUse、PostToolUse、Stop 钩子，自动重读计划、提醒更新与完成校验；Cursor 不支持钩子，需手动遵循流程。
- 优点对比：
  - Cursor：轻量、无需插件安装、规则即开即用。
  - Claude Code：自动化程度高、减少人为疏漏、适合大规模复杂任务。
- 缺点对比：
  - Cursor：需人工监督流程，易遗漏阶段更新或完成校验。
  - Claude Code：依赖插件与版本兼容性，存在缓存与路径问题。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L22-L41)
- [docs/installation.md](file://docs/installation.md#L139-L143)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L99-L154)

## 依赖关系分析
- 规则依赖：.cursor/rules/planning-with-files.mdc 依赖于三文件模板与脚本的存在。
- 文件依赖：task_plan.md 作为计划中心，驱动 findings.md 与 progress.md 的更新节奏。
- 工具依赖：check-complete.sh 依赖 task_plan.md 的结构与状态标记。

```mermaid
graph LR
R[".cursor/rules/planning-with-files.mdc"] --> TP["task_plan.md"]
R --> FD["findings.md"]
R --> PR["progress.md"]
IS["init-session.sh"] --> TP
IS --> FD
IS --> PR
CC["check-complete.sh"] --> TP
```

图表来源
- [docs/cursor.md](file://docs/cursor.md#L79-L111)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

章节来源
- [docs/cursor.md](file://docs/cursor.md#L79-L111)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 性能考虑
- 减少上下文压力：将大段信息写入文件而非塞入对话上下文，提高思考效率。
- 降低重复劳动：记录错误与解决方案，避免反复试错。
- 提升恢复能力：通过 session-catchup 机制（在 Cursor 中可参考）整合上次会话未同步的变更，缩短恢复时间。
- 会话管理：在 Claude Code 中建议禁用自动压缩以最大化上下文窗口，但在 Cursor 中更应关注手动流程的稳定性。

章节来源
- [README.md](file://README.md#L119-L156)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L41-L60)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L41-L53)

## 故障排除指南
- 规则未生效：确认 .cursor/rules/planning-with-files.mdc 是否存在于项目根目录，Cursor 会在打开项目时自动加载。
- 三文件未创建在正确位置：确保在项目根目录创建 task_plan.md、findings.md、progress.md，避免在技能安装目录中误放。
- 手动验证失败：结束前务必手动运行完成检查脚本，确保所有阶段标记为完成。
- 会话恢复：如需恢复上次会话未同步内容，参考 session-catchup 逻辑，结合 git diff 与当前规划文件进行同步。
- Cursor 专用问题：若遇到 Cursor 特有问题，参阅 Cursor 文档中的故障排除部分。

章节来源
- [docs/cursor.md](file://docs/cursor.md#L96-L98)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L40-L96)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L180-L194)
- [README.md](file://README.md#L119-L143)

## 结论
在 Cursor 中使用 Planning with Files 的关键在于：通过规则文件建立一致的工作范式，借助三文件模板与脚本工具实现自动化初始化与完成校验，同时依靠手动流程弥补钩子缺失带来的自动化不足。对于追求更高自动化程度的用户，可考虑迁移到 Claude Code 插件系统以获得完整的钩子支持。无论选择哪种环境，坚持“先建计划、及时记录、持续验证”的原则，都能显著提升复杂任务的可控性与交付质量。

## 附录

### 快速开始流程（Cursor）
- 创建三文件：使用 init-session.sh 或复制模板到项目根目录。
- 制定阶段：在 task_plan.md 中定义 3–7 个阶段并标记状态。
- 记录发现：每两次浏览/搜索后，立即在 findings.md 中记录关键信息。
- 更新进度：每个阶段完成后，在 task_plan.md 标记完成，在 progress.md 记录动作与测试结果。
- 完成校验：结束前手动运行完成检查脚本，确保所有阶段完成。

章节来源
- [docs/quickstart.md](file://docs/quickstart.md#L7-L106)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

### 工作流可视化（Cursor）
```mermaid
flowchart TD
Start(["开始"]) --> Create["创建三文件<br/>task_plan.md / findings.md / progress.md"]
Create --> Plan["制定阶段与目标"]
Plan --> Work["执行任务并记录"]
Work --> UpdateFindings["每两步更新 findings.md"]
Work --> UpdateProgress["阶段完成后更新 progress.md"]
Work --> UpdatePlan["阶段完成后更新 task_plan.md"]
UpdatePlan --> Verify{"全部阶段完成？"}
Verify --> |否| Work
Verify --> |是| Done(["结束"])
```

图表来源
- [docs/workflow.md](file://docs/workflow.md#L115-L158)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)