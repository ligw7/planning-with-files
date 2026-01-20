# PostToolUse 钩子

<cite>
**本文档引用的文件**
- [SKILL.md](file://planning-with-files/SKILL.md)
- [workflow.md](file://docs/workflow.md)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [session-catchup.py](file://scripts/session-catchup.py)
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py)
- [troubleshooting.md](file://docs/troubleshooting.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介

PostToolUse 钩子是 Planning with Files 技能中的一个关键自动化组件，它在文件写入和编辑操作后自动触发，帮助开发者识别文件更新事件并提醒他们检查任务状态。这个钩子基于 Claude Code 的工具使用钩子系统，专门监控 Write 和 Edit 工具的执行，并在每次成功的文件操作后显示状态提醒消息。

该钩子的设计理念源于 Manus AI 的上下文工程模式，通过持久化的 Markdown 文件作为"工作内存"，确保复杂任务的进度不会因为上下文窗口限制而丢失。PostToolUse 钩子通过自动提醒机制，确保开发者不会忘记在完成特定阶段后更新 task_plan.md 文件的状态。

## 项目结构

Plannning with Files 项目采用模块化设计，包含多个关键组件：

```mermaid
graph TB
subgraph "技能目录结构"
A[planning-with-files/] --> B[templates/]
A --> C[scripts/]
D[skills/] --> E[planning-with-files/]
E --> F[templates/]
E --> G[scripts/]
end
subgraph "模板文件"
B --> H[task_plan.md]
B --> I[findings.md]
B --> J[progress.md]
F --> H
F --> I
F --> J
end
subgraph "脚本文件"
C --> K[check-complete.sh]
C --> L[init-session.sh]
C --> M[session-catchup.py]
G --> K
G --> L
G --> M
end
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [workflow.md](file://docs/workflow.md#L161-L188)

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [workflow.md](file://docs/workflow.md#L1-L210)

## 核心组件

PostToolUse 钩子的核心功能由以下组件构成：

### 钩子配置
- **触发条件**: 仅在 Write 和 Edit 工具成功执行后触发
- **匹配器模式**: `"Write|Edit"`
- **执行命令**: 显示状态提醒消息

### 状态提醒机制
- **消息内容**: "[planning-with-files] File updated. If this completes a phase, update task_plan.md status."
- **触发时机**: 每次文件写入或编辑操作完成后
- **目的**: 提醒开发者检查当前阶段是否已完成

### 与任务规划文件的集成
- **task_plan.md**: 包含阶段状态跟踪（pending → in_progress → complete）
- **findings.md**: 存储研究发现和关键信息
- **progress.md**: 记录会话日志和测试结果

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [workflow.md](file://docs/workflow.md#L115-L160)

## 架构概览

PostToolUse 钩子在整个工作流程中扮演着重要的协调角色：

```mermaid
sequenceDiagram
participant User as 用户
participant Claude as Claude Code
participant Hook as PostToolUse 钩子
participant Files as 规划文件
participant Session as 会话恢复脚本
User->>Claude : 发起复杂任务
Claude->>Files : 创建 task_plan.md, findings.md, progress.md
Claude->>Hook : 预工具使用钩子 (PreToolUse)
Hook->>Files : 读取 task_plan.md 刷新目标
Claude->>User : 执行 Write/Edit 操作
Claude->>Hook : 工具使用后钩子 (PostToolUse)
Hook->>User : 显示状态提醒消息
Claude->>Session : 检查会话恢复需求
Session->>User : 提供未同步上下文报告
```

**图表来源**
- [workflow.md](file://docs/workflow.md#L7-L111)
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

## 详细组件分析

### PostToolUse 钩子实现

PostToolUse 钩子通过 YAML 配置文件定义，具有以下关键特性：

#### 配置参数
- **matcher**: `"Write|Edit"` - 仅匹配文件写入和编辑操作
- **hooks**: 数组形式的钩子定义
- **type**: `command` - 执行系统命令类型
- **command**: 显示提醒消息的 echo 命令

#### 匹配逻辑分析

```mermaid
flowchart TD
Start([工具调用开始]) --> CheckType{"工具类型检查"}
CheckType --> |Write| MatchWrite["匹配 Write 工具"]
CheckType --> |Edit| MatchEdit["匹配 Edit 工具"]
CheckType --> |其他| Skip["跳过钩子"]
MatchWrite --> Success["成功执行"]
MatchEdit --> Success
Success --> Trigger["触发 PostToolUse 钩子"]
Trigger --> ShowMsg["显示状态提醒消息"]
ShowMsg --> End([钩子执行完成])
Skip --> End
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L21-L25)

#### 状态提醒消息生成

钩子执行时生成的提醒消息包含以下信息：
- 明确标识来自 planning-with-files 技能
- 指示文件已更新
- 提醒检查阶段完成情况
- 引导更新 task_plan.md 状态

### 与会话恢复系统的集成

PostToolUse 钩子与会话恢复脚本形成完整的上下文管理闭环：

```mermaid
classDiagram
class PostToolUseHook {
+matcher : "Write|Edit"
+hooks : Command[]
+executeCommand() : void
+showReminder() : void
}
class SessionCatchupScript {
+PLANNING_FILES : ["task_plan.md","progress.md","findings.md"]
+scanForPlanningUpdate() : UpdateInfo
+extractMessagesFromSession() : Message[]
+generateReport() : void
}
class TaskPlanFile {
+phases : Phase[]
+currentPhase : string
+updateStatus() : void
+logCompletion() : void
}
PostToolUseHook --> TaskPlanFile : "提醒更新状态"
SessionCatchupScript --> TaskPlanFile : "检测最后更新"
SessionCatchupScript --> PostToolUseHook : "提供上下文"
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [session-catchup.py](file://scripts/session-catchup.py#L18-L95)

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [session-catchup.py](file://scripts/session-catchup.py#L1-L279)

### 阶段完成检查机制

PostToolUse 钩子帮助开发者识别何时应该更新任务状态：

#### 阶段状态转换
- **pending**: 未开始
- **in_progress**: 正在进行中
- **complete**: 已完成

#### 触发更新的时机
- 完成一个阶段的所有必要步骤
- 更新 task_plan.md 中的阶段状态
- 在 progress.md 中记录详细信息

**章节来源**
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L23-L84)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L23-L84)

## 依赖关系分析

PostToolUse 钩子与其他组件的依赖关系如下：

```mermaid
graph LR
subgraph "钩子系统"
A[PostToolUse 钩子] --> B[Write 工具]
A --> C[Edit 工具]
end
subgraph "文件系统"
D[task_plan.md] --> E[阶段状态跟踪]
F[findings.md] --> G[研究发现存储]
H[progress.md] --> I[会话日志记录]
end
subgraph "辅助脚本"
J[session-catchup.py] --> D
J --> H
K[check-complete.sh] --> D
end
A --> D
A --> J
B --> D
C --> D
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [session-catchup.py](file://scripts/session-catchup.py#L18-L18)

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [session-catchup.py](file://scripts/session-catchup.py#L1-L279)

## 性能考虑

PostToolUse 钩子的设计注重最小化性能影响：

### 轻量级实现
- 使用简单的 echo 命令显示消息
- 不执行复杂的文件操作
- 仅在 Write/Edit 成功后触发

### 触发频率控制
- 仅响应文件写入和编辑操作
- 避免对其他工具调用产生影响
- 减少不必要的钩子执行

### 内存效率
- 不缓存大量数据
- 快速执行并返回
- 最小化对 Claude Code 性能的影响

## 故障排除指南

### 常见问题及解决方案

#### PostToolUse 钩子不运行
**问题**: 写入或编辑操作后没有看到提醒消息

**可能原因**:
- Claude Code 版本低于 2.1.0
- 钩子仅在成功执行的 Write/Edit 操作后触发
- 匹配器模式设置为 "Write|Edit"

**解决方法**:
1. 确认 Claude Code 版本满足要求
2. 确保 Write/Edit 操作成功完成
3. 检查钩子配置中的匹配器模式

#### 钩子配置错误
**问题**: YAML 配置导致技能无法加载

**解决方法**:
1. 检查 YAML 缩进（必须使用空格而非制表符）
2. 确保第一行精确为 "---"
3. 使用在线 YAML 验证器检查语法

#### 会话恢复相关问题
**问题**: 会话恢复脚本无法正确检测最后更新

**解决方法**:
1. 确认 task_plan.md、progress.md、findings.md 文件存在
2. 检查文件路径是否正确
3. 验证文件权限设置

**章节来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L144-L205)

## 结论

PostToolUse 钩子作为 Planning with Files 技能的重要组成部分，通过自动化的状态提醒机制，有效解决了复杂任务中进度跟踪的问题。其简洁而高效的实现方式确保了最小的性能开销，同时提供了及时的状态提示。

该钩子的成功实施体现了 Manus AI 上下文工程的核心理念：将重要的信息从易失的上下文中转移到持久化的文件系统中。通过 task_plan.md 的状态跟踪、findings.md 的研究存储和 progress.md 的会话记录，开发者可以构建更加可靠和可持续的工作流程。

未来的发展方向包括：
- 增强状态检查的智能化程度
- 扩展支持更多的文件类型
- 提供更详细的进度可视化
- 集成版本控制系统的状态同步

这些改进将进一步提升 PostToolUse 钩子的价值，为开发者提供更好的任务管理和进度跟踪体验。