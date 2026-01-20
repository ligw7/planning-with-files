# API 参考文档

<cite>
**本文档引用的文件**
- [SKILL.md](file://planning-with-files/SKILL.md)
- [SKILL.md](file://skills/planning-with-files/SKILL.md)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh)
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh)
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py)
- [init-session.ps1](file://planning-with-files/scripts/init-session.ps1)
- [check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [findings.md](file://planning-with-files/templates/findings.md)
- [progress.md](file://planning-with-files/templates/progress.md)
- [reference.md](file://planning-with-files/reference.md)
- [examples.md](file://planning-with-files/examples.md)
- [README.md](file://README.md)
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
10. [附录](#附录)

## 简介

Planning with Files 是一个基于 Manus AI 上下文工程原则的 Claude Code 插件技能，通过持久化的 Markdown 文件实现复杂任务的规划、进度跟踪和知识存储。该技能的核心理念是"上下文窗口 = 内存（易失性，有限）；文件系统 = 磁盘（持久性，无限）"，任何重要的信息都应该写入磁盘。

该技能提供了三个核心文件：task_plan.md（任务计划）、findings.md（研究发现）和 progress.md（进度日志），以及完整的钩子系统来自动化工作流程。

## 项目结构

```mermaid
graph TB
subgraph "根目录"
Root[planning-with-files/]
Docs[docs/]
Templates[templates/]
Scripts[scripts/]
end
subgraph "插件技能目录"
SkillDir[planning-with-files/]
SkillTemplates[templates/]
SkillScripts[scripts/]
SkillConfig[SKILL.md]
end
subgraph "传统技能目录"
LegacyDir[skills/]
LegacySkill[planning-with-files/]
LegacyTemplates[templates/]
LegacyScripts[scripts/]
LegacyConfig[SKILL.md]
end
Root --> SkillDir
Root --> LegacyDir
Root --> Docs
Root --> Templates
Root --> Scripts
SkillDir --> SkillConfig
SkillDir --> SkillTemplates
SkillDir --> SkillScripts
LegacyDir --> LegacySkill
LegacySkill --> LegacyConfig
LegacySkill --> LegacyTemplates
LegacySkill --> LegacyScripts
```

**图表来源**
- [README.md](file://README.md#L165-L208)
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L50)

**章节来源**
- [README.md](file://README.md#L165-L208)
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L50)

## 核心组件

### 配置文件 SKILL.md 参数详解

SKILL.md 是技能的核心配置文件，定义了技能的基本信息、允许使用的工具和钩子系统。

#### 基本配置参数

| 参数名 | 类型 | 必需 | 默认值 | 描述 |
|--------|------|------|--------|------|
| name | string | 是 | - | 技能名称，必须为 `planning-with-files` |
| version | string | 是 | - | 技能版本号，如 "2.3.0" |
| description | string | 是 | - | 技能描述，简要说明功能 |
| user-invocable | boolean | 否 | false | 是否允许用户手动调用 |
| allowed-tools | array | 否 | [] | 允许使用的工具列表 |

#### 钩子配置系统

钩子系统是该技能的核心自动化机制，支持三种类型的钩子：

1. **PreToolUse** - 工具使用前钩子
2. **PostToolUse** - 工具使用后钩子  
3. **Stop** - 停止钩子

每个钩子可以配置多个匹配器规则和执行命令。

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

### 脚本接口规范

#### init-session.sh - 会话初始化脚本

**用途**: 初始化新的规划会话，创建三个核心文件

**参数**:
- `$1` (可选): 项目名称，默认为 "project"

**返回值**:
- 0: 成功创建或跳过已存在的文件
- 1: 文件操作失败

**使用方法**:
```bash
./init-session.sh "My Project"
```

**章节来源**
- [init-session.sh](file://planning-with-files/scripts/init-session.sh#L1-L121)

#### check-complete.sh - 完成状态检查脚本

**用途**: 检查任务计划中所有阶段是否已完成

**参数**:
- `$1` (可选): 任务计划文件路径，默认为 "task_plan.md"

**返回值**:
- 0: 所有阶段都已完成
- 1: 任务未完成或文件不存在

**使用方法**:
```bash
./check-complete.sh "task_plan.md"
```

**章节来源**
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L1-L45)

#### session-catchup.py - 会话恢复脚本

**用途**: 分析上一次会话以发现上次规划文件更新后的未同步上下文

**参数**:
- `project-path` (可选): 项目路径，默认为当前工作目录

**返回值**:
- 0: 成功分析或无未同步内容
- 1: 无法找到项目目录或无会话数据

**使用方法**:
```bash
python3 session-catchup.py "/path/to/project"
```

**章节来源**
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L1-L209)

### Windows PowerShell 支持

#### init-session.ps1 - Windows 会话初始化脚本

**用途**: Windows 环境下的会话初始化，功能与 bash 版本相同

**参数**:
- `-ProjectName`: 项目名称，默认为 "project"

**返回值**:
- 0: 成功创建或跳过已存在的文件
- 1: 文件操作失败

**使用方法**:
```powershell
.\init-session.ps1 -ProjectName "My Project"
```

**章节来源**
- [init-session.ps1](file://planning-with-files/scripts/init-session.ps1#L1-L121)

#### check-complete.ps1 - Windows 完成状态检查脚本

**用途**: Windows 环境下的完成状态检查，功能与 bash 版本相同

**参数**:
- `-PlanFile`: 任务计划文件路径，默认为 "task_plan.md"

**返回值**:
- 0: 所有阶段都已完成
- 1: 任务未完成或文件不存在

**使用方法**:
```powershell
.\check-complete.ps1 -PlanFile "task_plan.md"
```

**章节来源**
- [check-complete.ps1](file://planning-with-files/scripts/check-complete.ps1#L1-L43)

## 架构概览

```mermaid
graph TB
subgraph "用户交互层"
User[用户]
Claude[Claude Code]
end
subgraph "技能层"
Skill[Planning with Files 技能]
Hooks[钩子系统]
Scripts[辅助脚本]
end
subgraph "文件系统层"
TaskPlan[task_plan.md]
Findings[findings.md]
Progress[progress.md]
Templates[模板文件]
end
subgraph "会话管理"
SessionData[会话数据存储]
Catchup[会话恢复]
end
User --> Claude
Claude --> Skill
Skill --> Hooks
Skill --> Scripts
Skill --> TaskPlan
Skill --> Findings
Skill --> Progress
Skill --> Templates
Skill --> SessionData
SessionData --> Catchup
Hooks --> |"PreToolUse"| TaskPlan
Hooks --> |"PostToolUse"| TaskPlan
Hooks --> |"Stop"| Scripts
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [README.md](file://README.md#L104-L116)

## 详细组件分析

### 钩子系统 API 规范

#### PreToolUse 钩子

**触发条件**:
- 在任何工具使用前自动触发
- 匹配器规则: "Write|Edit|Bash|Read|Glob|Grep"

**执行流程**:
1. 检测到工具调用
2. 应用匹配器规则
3. 执行预处理命令
4. 继续工具调用

**命令执行**:
```bash
cat task_plan.md 2>/dev/null | head -30 || true
```

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L20)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L20)

#### PostToolUse 钩子

**触发条件**:
- 在 Write 或 Edit 工具使用后触发
- 匹配器规则: "Write|Edit"

**执行流程**:
1. 检测到文件写入操作
2. 应用匹配器规则
3. 执行后处理命令
4. 显示提醒信息

**命令执行**:
```bash
echo '[planning-with-files] File updated. If this completes a phase, update task_plan.md status.'
```

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L21-L25)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L21-L25)

#### Stop 钩子

**触发条件**:
- 当用户请求停止技能时触发
- 用于验证任务完成状态

**执行流程**:
1. 检测停止请求
2. 检测操作系统类型
3. 优先使用 PowerShell (Windows)
4. 回退到 Bash (Unix/Linux/macOS)
5. 执行完成状态检查

**命令执行**:
```bash
if command -v pwsh &> /dev/null && [[ "$OSTYPE" == "msys" || "$OSTYPE" == "win32" || "$OS" == "Windows_NT" ]]; then
  pwsh -ExecutionPolicy Bypass -File "${CLAUDE_PLUGIN_ROOT}/scripts/check-complete.ps1" 2>/dev/null || powershell -ExecutionPolicy Bypass -File "${CLAUDE_PLUGIN_ROOT}/scripts/check-complete.ps1" 2>/dev/null || bash "${CLAUDE_PLUGIN_ROOT}/scripts/check-complete.sh"
else
  bash "${CLAUDE_PLUGIN_ROOT}/scripts/check-complete.sh"
fi
```

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L26-L34)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L26-L34)

### 文件管理系统

#### task_plan.md - 任务计划文件

**用途**: 跟踪任务阶段和进度，包含完整的项目路线图

**核心结构**:
- Goal: 任务目标描述
- Current Phase: 当前阶段标识
- Phases: 阶段列表及状态
- Key Questions: 重要问题清单
- Decisions Made: 技术决策记录
- Errors Encountered: 错误处理记录

**状态管理**:
- pending: 未开始
- in_progress: 进行中
- complete: 已完成

**章节来源**
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L1-L133)

#### findings.md - 研究发现文件

**用途**: 存储任务过程中的所有发现和决策

**核心结构**:
- Requirements: 用户需求分解
- Research Findings: 关键发现
- Technical Decisions: 技术选择及理由
- Issues Encountered: 遇到的问题及解决方案
- Resources: 有用的资源链接
- Visual/Browser Findings: 视觉内容的文字化

**章节来源**
- [findings.md](file://planning-with-files/templates/findings.md#L1-L96)

#### progress.md - 进度日志文件

**用途**: 会话的详细时间线记录

**核心结构**:
- Session: 会话日期
- Phase X: 各阶段的详细记录
- Test Results: 测试结果表格
- Error Log: 详细的错误日志
- 5-Question Reboot Check: 上下文检查

**章节来源**
- [progress.md](file://planning-with-files/templates/progress.md#L1-L115)

### 会话恢复机制

```mermaid
sequenceDiagram
participant User as 用户
participant Skill as Planning Skill
participant Session as 会话数据
participant Catchup as 会话恢复脚本
participant Files as 规划文件
User->>Skill : 调用 /planning-with-files
Skill->>Session : 检查会话数据
Session->>Catchup : 分析上一次会话
Catchup->>Session : 查找最后更新时间
Session->>Catchup : 提取未同步消息
Catchup->>User : 显示恢复报告
User->>Files : 更新规划文件
User->>Skill : 继续任务
```

**图表来源**
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L141-L205)

**章节来源**
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L1-L209)

## 依赖关系分析

```mermaid
graph TB
subgraph "配置依赖"
SKILL[SKILL.md]
Tools[Allowed Tools]
Hooks[Hook Config]
end
subgraph "脚本依赖"
InitSession[init-session.sh]
CheckComplete[check-complete.sh]
SessionCatchup[session-catchup.py]
InitSessionPS[init-session.ps1]
CheckCompletePS[check-complete.ps1]
end
subgraph "文件依赖"
TaskPlan[task_plan.md]
Findings[findings.md]
Progress[progress.md]
Templates[Template Files]
end
SKILL --> Tools
SKILL --> Hooks
Hooks --> CheckComplete
Hooks --> SessionCatchup
InitSession --> TaskPlan
InitSession --> Findings
InitSession --> Progress
CheckComplete --> TaskPlan
SessionCatchup --> TaskPlan
SessionCatchup --> Progress
SessionCatchup --> Findings
InitSessionPS --> TaskPlan
InitSessionPS --> Findings
InitSessionPS --> Progress
CheckCompletePS --> TaskPlan
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L6-L35)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh#L12-L116)
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L6-L44)

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L6-L35)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh#L12-L116)

## 性能考虑

### 上下文工程优化

根据 Manus AI 的研究，该技能实现了以下性能优化策略：

1. **KV-Cache 缓存优化**: 保持提示词前缀稳定，避免缓存失效
2. **注意力操控**: 通过定期读取任务计划文件维持目标在注意力窗口中
3. **外部记忆**: 将重要信息存储在文件系统而非上下文中

### 文件系统访问优化

- 使用高效的文件读取模式，避免不必要的上下文加载
- 实现增量更新机制，只处理必要的文件部分
- 采用正则表达式进行快速状态匹配

### 跨平台兼容性

- 提供 Bash 和 PowerShell 两种实现，确保 Windows 和 Unix 系统的兼容性
- 自动检测操作系统类型并选择合适的执行方式
- 统一的错误处理和返回码标准

## 故障排除指南

### 常见问题及解决方案

#### 1. 钩子命令执行失败

**症状**: 钩子命令没有按预期执行

**可能原因**:
- 文件权限问题
- 路径配置错误
- 环境变量未设置

**解决步骤**:
1. 检查脚本文件权限
2. 验证 CLAUDE_PLUGIN_ROOT 环境变量
3. 手动测试命令执行

#### 2. 会话恢复功能异常

**症状**: session-catchup.py 无法找到上一次会话数据

**可能原因**:
- 项目目录格式不正确
- 会话数据文件损坏
- 权限不足

**解决步骤**:
1. 检查项目路径格式
2. 验证 ~/.claude/projects/ 目录权限
3. 手动检查会话文件存在性

#### 3. 完成状态检查失败

**症状**: check-complete.sh 返回错误状态

**可能原因**:
- task_plan.md 格式不正确
- 阶段状态标记错误
- 文件编码问题

**解决步骤**:
1. 验证 task_plan.md 结构完整性
2. 检查阶段状态标记格式
3. 确认文件编码为 UTF-8

**章节来源**
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py#L141-L205)
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh#L8-L12)

## 结论

Planning with Files 技能通过其精心设计的钩子系统、文件管理和会话恢复机制，为复杂任务提供了强大的自动化支持。该技能的核心价值在于：

1. **可持续的工作流**: 通过文件系统实现持久化记忆
2. **自动化管理**: 钩子系统减少手动干预
3. **跨平台兼容**: 支持多种操作系统和开发环境
4. **上下文工程**: 基于 Manus AI 的最佳实践

该技能特别适合需要长期维护、多步骤的复杂项目，能够显著提高开发效率和代码质量。

## 附录

### 使用场景示例

#### 场景 1: 研究任务
- 创建 task_plan.md 列出研究阶段
- 使用 findings.md 记录研究发现
- 通过 progress.md 跟踪研究进度

#### 场景 2: 错误修复
- 在 task_plan.md 中记录修复计划
- 在 findings.md 中记录错误分析
- 使用 progress.md 记录修复过程

#### 场景 3: 功能开发
- 设计开发阶段并在 task_plan.md 中规划
- 记录技术决策在 findings.md 中
- 通过 progress.md 跟踪开发里程碑

### 最佳实践建议

1. **始终先创建任务计划**: 在开始任何工作之前先创建 task_plan.md
2. **遵循 2-Action 规则**: 每次查看/浏览/搜索后立即更新 findings.md
3. **定期更新进度**: 在每个阶段完成后更新 progress.md
4. **记录所有错误**: 详细记录遇到的问题和解决方案
5. **使用钩子自动化**: 充分利用 PreToolUse、PostToolUse 和 Stop 钩子

**章节来源**
- [examples.md](file://planning-with-files/examples.md#L1-L203)
- [reference.md](file://planning-with-files/reference.md#L1-L219)