# SKILL.md 配置 API

<cite>
**本文引用的文件**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md)
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1)
- [planning-with-files/scripts/init-session.sh](file://planning-with-files/scripts/init-session.sh)
- [planning-with-files/scripts/session-catchup.py](file://planning-with-files/scripts/session-catchup.py)
- [planning-with-files/templates/task_plan.md](file://planning-with-files/templates/task_plan.md)
- [planning-with-files/templates/findings.md](file://planning-with-files/templates/findings.md)
- [planning-with-files/templates/progress.md](file://planning-with-files/templates/progress.md)
- [planning-with-files/reference.md](file://planning-with-files/reference.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可维护性考量](#性能与可维护性考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置示例与最佳实践](#附录配置示例与最佳实践)

## 简介
本文件为 SKILL.md 配置文件的完整 API 参考，面向使用该技能的用户与集成方，系统化说明 YAML 结构、顶级参数语义、工具限制、钩子（hooks）配置、匹配器（matcher）规则、命令执行机制与平台适配逻辑，并提供验证规则、错误处理与最佳实践建议。内容基于仓库中的 SKILL.md 配置与配套脚本、模板文件进行归纳总结。

## 项目结构
仓库中与 SKILL.md 配置直接相关的核心位置如下：
- 技能配置文件：位于技能根目录下的 SKILL.md（YAML 头部定义）
- 脚本与自动化：scripts 目录下包含初始化、完成检查、会话恢复等脚本
- 模板文件：templates 目录下包含 task_plan.md、findings.md、progress.md 的模板
- 参考文档：reference.md 提供“Manus 原则”背景知识，有助于理解文件用途与约束

```mermaid
graph TB
A["SKILL.md<br/>技能配置"] --> B["PreToolUse 钩子<br/>读写前触发"]
A --> C["PostToolUse 钩子<br/>写编辑后触发"]
A --> D["Stop 钩子<br/>停止时触发"]
D --> E["check-complete.sh<br/>Linux/macOS"]
D --> F["check-complete.ps1<br/>Windows PowerShell"]
A --> G["allowed-tools<br/>工具白名单"]
A --> H["user-invocable<br/>是否允许用户调用"]
A --> I["templates/<br/>task_plan.md / findings.md / progress.md"]
```

图表来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)
- [planning-with-files/templates/task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)
- [planning-with-files/templates/findings.md](file://planning-with-files/templates/findings.md#L1-L96)
- [planning-with-files/templates/progress.md](file://planning-with-files/templates/progress.md#L1-L115)

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

## 核心组件
- 顶级参数
  - name：技能名称，用于标识与展示
  - version：版本号，便于追踪与兼容性管理
  - description：技能描述，帮助用户理解用途
  - user-invocable：布尔值，控制是否允许用户直接调用该技能
  - allowed-tools：数组，限定该技能可用的工具集合
- hooks：钩子配置，支持三类钩子
  - PreToolUse：在工具使用前触发
  - PostToolUse：在工具使用后触发
  - Stop：在停止阶段触发，常用于任务完成检查
- matcher：正则表达式，用于匹配即将使用的工具名，决定是否执行对应钩子
- command：字符串或多行字符串，定义要执行的命令；支持跨平台条件判断与路径变量

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L2-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L2-L35)

## 架构总览
SKILL.md 配置通过 YAML 头部定义技能元数据与行为边界，结合 hooks 在关键生命周期点注入命令执行，以实现：
- 工具使用前的上下文提示与状态刷新
- 工具使用后的结果反馈与状态更新提示
- 停止阶段的任务完成度校验与平台适配

```mermaid
sequenceDiagram
participant U as "用户/系统"
participant K as "技能加载器"
participant S as "SKILL.md"
participant H as "钩子执行器"
participant C as "命令执行环境"
participant T as "模板/计划文件"
U->>K : 请求执行某工具
K->>S : 读取 SKILL.md 头部与 hooks
S-->>K : 返回 allowed-tools 与 hooks 定义
K->>H : 匹配 PreToolUse.matchers
H->>C : 执行 PreToolUse.command如读取 task_plan.md
C-->>H : 输出结果
H-->>K : 上下文已刷新
K->>T : 执行工具Read/Write/Edit/Bash/Glob/Grep/WebFetch/WebSearch
K->>H : 匹配 PostToolUse.matchers
H->>C : 执行 PostToolUse.command如输出更新提示
C-->>H : 执行完成
U->>K : 请求停止
K->>H : 匹配 Stop.hooks
H->>C : 执行 Stop.command平台检测与脚本调用
C-->>H : 返回退出码
H-->>K : 任务完成检查结果
```

图表来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)

## 详细组件分析

### 顶级参数与工具限制
- name、version、description：用于标识技能与版本信息，便于展示与审计
- user-invocable：布尔值，控制是否允许用户直接调用该技能
- allowed-tools：数组，限定该技能可用的工具集合。当前配置包含 Read、Write、Edit、Bash、Glob、Grep、WebFetch、WebSearch 八个工具，确保技能仅在受控工具集内运行

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L2-L14)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L2-L14)

### hooks：PreToolUse
- 作用：在工具使用前触发，用于刷新上下文或提示
- matcher：正则表达式，匹配即将使用的工具名。当前配置对 Write、Edit、Bash、Read、Glob、Grep 进行匹配
- command：执行命令，例如读取 task_plan.md 的前若干行作为上下文提示
- 执行时机：在工具调用前，确保后续操作基于最新计划状态

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L16-L20)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L16-L20)

### hooks：PostToolUse
- 作用：在工具使用后触发，用于记录结果或提示下一步动作
- matcher：正则表达式，匹配 Write、Edit 等写入类工具
- command：执行命令，例如输出一条提示，提醒用户在完成阶段后更新 task_plan.md 的状态
- 执行时机：在写入类工具完成后，及时固化状态变更

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L21-L25)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L21-L25)

### hooks：Stop
- 作用：在停止阶段触发，用于任务完成度检查与平台适配
- matcher：未设置，表示对所有停止事件生效
- command：跨平台条件判断与脚本调用
  - Windows 平台优先尝试 pwsh，失败回退 powershell，再回退到 bash
  - 非 Windows 平台直接使用 bash
  - 调用 check-complete.sh 或 check-complete.ps1，根据 task_plan.md 中的阶段状态判断是否完成
- 退出码约定：0 表示完成，非 0 表示未完成，阻止停止流程继续

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L26-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L26-L35)
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)

### matcher 正则表达式与匹配逻辑
- matcher 采用正则表达式，匹配工具名
- 当工具名与 matcher 匹配时，对应的 hooks 将被执行
- 建议：
  - 使用精确的工具名或合理的分组，避免误触发
  - 对于多个工具，使用管道符连接（如 Write|Edit|Bash）

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L17-L22)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L17-L22)

### 命令执行机制与平台适配
- command 支持单行或多行字符串，可包含 shell 特性与变量
- 平台适配：
  - Windows：优先尝试 pwsh，失败回退 powershell，再回退到 bash
  - 非 Windows：直接使用 bash
- 变量：
  - CLAUDE_PLUGIN_ROOT：技能根目录，用于定位脚本与模板
  - OSTYPE/OS：用于判断操作系统类型，实现条件分支

章节来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L29-L34)

### 文件用途与模板
- task_plan.md：阶段跟踪、进度与决策，应在每个阶段完成后更新状态
- findings.md：研究发现、技术决策与资源链接，应遵循“每两次浏览/搜索后立即写入”的原则
- progress.md：会话日志、测试结果与错误记录，应持续更新

章节来源
- [planning-with-files/templates/task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)
- [planning-with-files/templates/findings.md](file://planning-with-files/templates/findings.md#L1-L96)
- [planning-with-files/templates/progress.md](file://planning-with-files/templates/progress.md#L1-L115)
- [planning-with-files/reference.md](file://planning-with-files/reference.md#L168-L176)

## 依赖关系分析
- SKILL.md 依赖脚本与模板：
  - Stop 钩子依赖 check-complete.sh 或 check-complete.ps1
  - PreToolUse 钩子依赖 task_plan.md 的存在与内容
  - PostToolUse 钩子依赖 Write/Edits 的执行结果
- 脚本依赖：
  - check-complete.sh 使用 grep 统计 task_plan.md 中的阶段与状态
  - check-complete.ps1 使用正则统计 task_plan.md 中的阶段与状态
  - session-catchup.py 依赖项目历史会话日志，用于恢复上下文

```mermaid
graph LR
SKILL["SKILL.md"] --> PC["check-complete.sh"]
SKILL --> PP["check-complete.ps1"]
SKILL --> TP["task_plan.md"]
SKILL --> FD["findings.md"]
SKILL --> PR["progress.md"]
PC --> TP
PP --> TP
SC["session-catchup.py"] --> TP
SC --> FD
SC --> PR
```

图表来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)
- [planning-with-files/scripts/session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L1-L209)
- [planning-with-files/templates/task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)
- [planning-with-files/templates/findings.md](file://planning-with-files/templates/findings.md#L1-L96)
- [planning-with-files/templates/progress.md](file://planning-with-files/templates/progress.md#L1-L115)

## 性能与可维护性考量
- 工具白名单：通过 allowed-tools 控制工具集，降低运行风险与资源消耗
- 钩子粒度：PreToolUse 与 PostToolUse 的轻量命令可减少上下文污染，提高稳定性
- 平台适配：Stop 钩子的条件判断避免了硬编码平台差异，提升可移植性
- 模板一致性：统一的模板结构有助于减少解析与渲染开销，便于自动化处理

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 停止阶段无法完成
  - 检查 task_plan.md 是否存在且包含阶段与状态标记
  - 确认 Stop.command 的返回码是否为 0
  - Windows 平台确认 pwsh/powershell 是否可用，必要时回退到 bash
- PreToolUse 命令无输出
  - 确认 task_plan.md 存在且有内容
  - 检查命令权限与路径变量（如 CLAUDE_PLUGIN_ROOT）
- PostToolUse 未触发
  - 确认 matcher 是否正确匹配 Write/Edits
  - 检查工具调用是否实际产生写入
- 会话恢复上下文缺失
  - 确认 session-catchup.py 的输入路径与历史会话日志是否存在
  - 检查会话日志大小阈值与消息过滤逻辑

章节来源
- [planning-with-files/scripts/check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)
- [planning-with-files/scripts/check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)
- [planning-with-files/scripts/session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L141-L209)

## 结论
SKILL.md 配置通过清晰的顶级参数与 hooks 机制，将工具使用过程中的上下文刷新、结果反馈与任务完成检查有机串联，配合平台适配与模板文件，形成一套稳定、可扩展的文件型规划工作流。建议在生产环境中严格遵守工具白名单、正则匹配与平台适配策略，以获得一致的行为与可靠的自动化体验。

[本节为总结性内容，不直接分析具体文件]

## 附录：配置示例与最佳实践

### 配置示例（字段与含义）
- name：技能名称
- version：版本号
- description：技能描述
- user-invocable：是否允许用户调用
- allowed-tools：工具白名单数组
- hooks：
  - PreToolUse：在工具使用前触发，用于刷新上下文
  - PostToolUse：在工具使用后触发，用于提示与记录
  - Stop：在停止阶段触发，用于完成度检查与平台适配

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L2-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L2-L35)

### 参数说明与验证规则
- name、version、description：字符串，必填或建议填写
- user-invocable：布尔值，缺省时按实现默认处理
- allowed-tools：数组，元素必须为受支持的工具名
- hooks：对象，包含 PreToolUse、PostToolUse、Stop 三个键
  - 每个钩子可包含多个条目，每个条目包含：
    - matcher：正则表达式，匹配工具名
    - hooks：数组，包含 type 与 command
      - type：固定为 command
      - command：字符串或多行字符串，支持 shell 语法与变量

章节来源
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)

### 最佳实践建议
- 工具限制：仅开放必要的工具，避免不必要的安全与性能风险
- 匹配器正则：使用精确匹配，避免误触发；对多个工具使用管道符组合
- 命令执行：尽量保持命令轻量，避免长时间阻塞；在 Windows 平台优先尝试 pwsh，失败回退 powershell 再回退 bash
- 文件管理：遵循模板规范，确保 task_plan.md、findings.md、progress.md 的结构与状态一致
- 错误处理：Stop 钩子应返回明确的退出码，以便上层系统正确判断任务完成状态

[本节为通用指导，不直接分析具体文件]