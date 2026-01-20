# PreToolUse 钩子

<cite>
**本文档引用的文件**
- [SKILL.md](file://planning-with-files/SKILL.md)
- [SKILL.md](file://skills/planning-with-files/SKILL.md)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [workflow.md](file://docs/workflow.md)
- [troubleshooting.md](file://docs/troubleshooting.md)
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py)
- [session-catchup.py](file://skills/planning-with-files/scripts/session-catchup.py)
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh)
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh)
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

PreToolUse 钩子是 Planning with Files 技能中的关键自动化组件，负责在工具使用前自动读取 task_plan.md 文件内容，为 AI 代理提供最新的任务状态和决策信息。该钩子通过正则表达式匹配机制，确保在执行 Write、Edit、Bash、Read、Glob、Grep 等工具操作前自动刷新代理的注意力窗口。

该钩子的设计理念基于 Manus AI 的"上下文工程"原则，通过持久化的 Markdown 文件作为"磁盘上的工作内存"，解决 AI 代理易失性记忆的问题，防止在超过 50 次工具调用后忘记原始目标。

## 项目结构

Plannning with Files 项目采用模块化设计，包含多个版本的实现以支持不同的 IDE：

```mermaid
graph TB
subgraph "项目根目录"
A[README.md] --> B[docs/]
A --> C[examples/]
A --> D[templates/]
A --> E[scripts/]
end
subgraph "技能实现"
F[planning-with-files/] --> G[SKILL.md]
F --> H[scripts/]
F --> I[templates/]
J[skills/] --> K[planning-with-files/]
K --> L[SKILL.md]
K --> M[scripts/]
K --> N[templates/]
end
subgraph "文档系统"
B --> O[installation.md]
B --> P[quickstart.md]
B --> Q[workflow.md]
B --> R[troubleshooting.md]
B --> S[cursor.md]
B --> T[kilocode.md]
B --> U[opencode.md]
B --> V[codex.md]
B --> W[windows.md]
end
```

**图表来源**
- [README.md](file://README.md#L165-L208)
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)

**章节来源**
- [README.md](file://README.md#L165-L208)

## 核心组件

### PreToolUse 钩子配置

PreToolUse 钩子在 SKILL.md 配置文件中定义，包含以下关键参数：

- **匹配器模式**: `"Write|Edit|Bash|Read|Glob|Grep"`
- **触发条件**: 在任何工具操作前自动执行
- **执行命令**: `cat task_plan.md 2>/dev/null | head -30 || true`

### 匹配器正则表达式逻辑

匹配器使用 OR 操作符连接多个工具类型，确保钩子在以下场景中触发：

```mermaid
flowchart TD
A[工具调用请求] --> B{匹配器检查}
B --> |Write| C[触发钩子]
B --> |Edit| C
B --> |Bash| C
B --> |Read| C
B --> |Glob| C
B --> |Grep| C
B --> |其他| D[不触发]
C --> E[执行预处理命令]
E --> F[读取 task_plan.md]
F --> G[限制输出大小]
G --> H[更新代理上下文]
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L17-L20)

### 输出限制机制

`head -30` 命令确保只返回 task_plan.md 文件的前 30 行，这种设计有以下优势：

- **性能优化**: 避免大文件传输造成的延迟
- **上下文控制**: 保持注意力窗口的专注性
- **资源节约**: 减少不必要的带宽消耗

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L17-L20)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L17-L20)

## 架构概览

PreToolUse 钩子在整个工作流程中扮演着关键的协调角色：

```mermaid
sequenceDiagram
participant User as 用户
participant Agent as AI 代理
participant Hook as PreToolUse 钩子
participant FS as 文件系统
participant Plan as task_plan.md
User->>Agent : 发起复杂任务请求
Agent->>FS : 创建规划文件
FS-->>Agent : 文件就绪
loop 工作循环
Agent->>Hook : 工具调用前检查
Hook->>Plan : 读取最新状态
Plan-->>Hook : 返回前30行内容
Hook-->>Agent : 更新上下文
Agent->>FS : 执行工具操作
FS-->>Agent : 操作结果
Agent->>Hook : 工具调用后提醒
Hook-->>Agent : 提醒更新计划
end
Agent->>Hook : 任务完成检查
Hook->>Plan : 验证所有阶段完成
Plan-->>Hook : 返回完成状态
Hook-->>Agent : 最终确认
```

**图表来源**
- [workflow.md](file://docs/workflow.md#L28-L95)
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

## 详细组件分析

### 命令执行流程

PreToolUse 钩子的命令执行遵循严格的错误处理策略：

```mermaid
flowchart TD
A[钩子触发] --> B[检查 task_plan.md 存在性]
B --> |存在| C[执行 cat task_plan.md]
B --> |不存在| D[静默成功处理]
C --> E[重定向标准错误到 /dev/null]
E --> F[管道传递到 head -30]
F --> G[错误处理: || true]
D --> H[返回空输出]
G --> I[输出前30行内容]
I --> J[更新代理注意力窗口]
H --> J
J --> K[钩子执行完成]
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L19-L20)

### 上下文注入机制

钩子通过以下步骤将 task_plan.md 内容注入到 AI 代理的上下文中：

1. **文件读取**: 使用 `cat` 命令读取整个 task_plan.md 文件
2. **错误隔离**: 通过 `2>/dev/null` 将标准错误重定向到空设备
3. **内容截断**: 使用 `head -30` 限制输出为前 30 行
4. **失败保护**: 添加 `|| true` 确保即使文件不存在也返回成功状态

### 文件模板结构

task_plan.md 采用标准化的 Markdown 结构，包含以下关键部分：

```mermaid
classDiagram
class TaskPlan {
+Goal 目标声明
+CurrentPhase 当前阶段
+Phases 阶段列表
+KeyQuestions 关键问题
+DecisionsMade 决策记录
+ErrorsEncountered 错误日志
+Notes 备注说明
}
class Phase {
+phaseName 阶段名称
+tasks 任务清单
+status 状态标记
+completionDate 完成日期
}
class Decision {
+decision 决策内容
+rationale 理由说明
+date 日期时间
}
class ErrorEntry {
+errorType 错误类型
+attemptNumber 尝试次数
+resolution 解决方案
+timestamp 时间戳
}
TaskPlan --> Phase : 包含
TaskPlan --> Decision : 记录
TaskPlan --> ErrorEntry : 跟踪
Phase --> Decision : 可能影响
Phase --> ErrorEntry : 可能产生
```

**图表来源**
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)

**章节来源**
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)
- [task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)

## 依赖关系分析

PreToolUse 钩子与项目其他组件存在紧密的依赖关系：

```mermaid
graph TB
subgraph "钩子层"
A[PreToolUse 钩子]
B[PostToolUse 钩子]
C[Stop 钩子]
end
subgraph "文件系统"
D[task_plan.md]
E[findings.md]
F[progress.md]
end
subgraph "辅助脚本"
G[check-complete.sh]
H[init-session.sh]
I[session-catchup.py]
end
subgraph "配置文件"
J[SKILL.md]
K[workflow.md]
L[troubleshooting.md]
end
A --> D
B --> D
C --> G
D --> H
E --> H
F --> H
I --> D
I --> F
I --> E
A --> J
B --> J
C --> J
J --> K
K --> L
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [workflow.md](file://docs/workflow.md#L1-L188)

### 错误处理策略

钩子实现了多层次的错误处理机制：

| 错误类型 | 处理方式 | 影响范围 |
|---------|---------|---------|
| 文件不存在 | 静默成功，返回空输出 | 无功能降级 |
| 权限不足 | 标准错误被重定向，不影响主流程 | 继续执行 |
| 系统资源不足 | `|| true` 确保命令成功退出码 | 钩子继续运行 |
| 内容过大 | 自动截断到前30行 | 性能优化 |

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L19-L20)
- [troubleshooting.md](file://docs/troubleshooting.md#L120-L122)

## 性能考虑

### 输出限制优化

PreToolUse 钩子通过 `head -30` 实现了智能的输出限制：

- **内存效率**: 避免加载整个文件到内存
- **网络带宽**: 减少不必要的数据传输
- **响应时间**: 快速更新代理注意力窗口
- **上下文质量**: 保持相关信息的完整性

### 缓存策略

虽然钩子本身不实现传统缓存，但通过以下机制实现类似效果：

- **文件系统缓存**: 操作系统自动缓存最近访问的文件
- **会话内复用**: 同一会话中多次调用共享同一文件状态
- **增量更新**: 只读取必要的前30行内容

## 故障排除指南

### 常见问题诊断

#### 钩子未触发

**症状**: PreToolUse 钩子没有按预期执行

**可能原因**:
1. Claude Code 版本过低（需要 v2.1.0+）
2. 技能安装路径错误
3. task_plan.md 文件不存在
4. YAML 配置语法错误

**解决方案**:
```bash
# 检查 Claude Code 版本
claude --version

# 验证技能安装
ls ~/.claude/skills/planning-with-files/

# 检查 task_plan.md 是否存在
ls -la task_plan.md

# 启用调试模式
claude --debug
```

#### 文件不存在处理

当 task_plan.md 不存在时，钩子会执行静默成功处理：

```mermaid
flowchart TD
A[钩子触发] --> B{task_plan.md 存在?}
B --> |是| C[正常读取文件]
B --> |否| D[静默成功]
C --> E[返回文件内容]
D --> F[返回空内容]
E --> G[更新代理上下文]
F --> G
```

**图表来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L120-L122)

#### YAML 配置错误

常见的 YAML 配置错误包括：

- **制表符错误**: 使用制表符而非空格缩进
- **首行格式**: 第一行必须是 `---` 且无前置空行
- **缩进不一致**: 混合使用制表符和空格

**章节来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L100-L129)
- [troubleshooting.md](file://docs/troubleshooting.md#L197-L217)

### 调试方法

#### 启用详细日志

```bash
# 在 Claude Code 中启用调试模式
claude --debug

# 检查技能加载日志
tail -f ~/.claude/logs/skill.log
```

#### 手动验证钩子功能

```bash
# 手动测试钩子命令
cat task_plan.md 2>/dev/null | head -30 || true

# 检查文件权限
ls -la task_plan.md

# 验证文件内容
head -30 task_plan.md
```

#### 会话恢复验证

使用 session-catchup.py 脚本验证会话恢复功能：

```bash
# 检查上次会话的未同步上下文
python3 ~/.claude/skills/planning-with-files/scripts/session-catchup.py "$(pwd)"

# 查看会话文件位置
ls -la ~/.claude/projects/
```

**章节来源**
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L141-L205)

## 结论

PreToolUse 钩子通过精心设计的正则表达式匹配机制和智能的输出限制策略，成功解决了 AI 代理在复杂任务执行过程中面临的目标遗忘和注意力分散问题。其核心价值体现在：

1. **自动化程度高**: 无需人工干预即可在每次工具调用前自动刷新任务状态
2. **性能优化**: 通过输出限制确保快速响应和高效资源利用
3. **错误容忍性强**: 即使在文件不存在等异常情况下也能保持系统稳定
4. **上下文工程**: 实现了 Manus AI 的"文件系统即记忆"理念

该钩子的设计充分体现了现代 AI 辅助工具的发展趋势，即将持久化存储与智能代理相结合，为用户提供更加可靠和高效的开发体验。通过持续的优化和改进，PreToolUse 钩子将继续在复杂任务管理和知识工程领域发挥重要作用。