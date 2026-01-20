# Stop 钩子

<cite>
**本文档引用的文件**
- [SKILL.md](file://skills/planning-with-files/SKILL.md)
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
- [workflow.md](file://docs/workflow.md)
- [windows.md](file://docs/windows.md)
- [troubleshooting.md](file://docs/troubleshooting.md)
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

## 简介

Stop 钩子是 planning-with-files 技能中的关键组件，负责在用户尝试停止 AI 会话时验证任务完成状态。该钩子通过检查 `task_plan.md` 文件中的所有任务阶段状态，确保只有当所有阶段都已完成时才允许停止，从而防止半途而废的工作被标记为完成。

该实现采用了跨平台兼容的设计，支持 Windows PowerShell 和 Unix/Linux Bash 环境，通过智能的脚本选择机制确保在不同操作系统上都能正常工作。

## 项目结构

planning-with-files 技能采用模块化设计，将功能按职责清晰分离：

```mermaid
graph TB
subgraph "技能目录结构"
A[skills/planning-with-files/] --> B[scripts/]
A --> C[templates/]
A --> D[SKILL.md]
B --> E[check-complete.ps1]
B --> F[check-complete.sh]
B --> G[init-session.sh]
B --> H[session-catchup.py]
C --> I[task_plan.md]
C --> J[findings.md]
C --> K[progress.md]
end
subgraph "根目录脚本"
L[scripts/] --> M[check-complete.ps1]
L --> N[check-complete.sh]
end
subgraph "文档"
O[docs/] --> P[workflow.md]
O --> Q[windows.md]
O --> R[troubleshooting.md]
end
```

**图表来源**
- [README.md](file://README.md#L168-L208)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

**章节来源**
- [README.md](file://README.md#L168-L208)
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

## 核心组件

Stop 钩子的核心功能由以下三个主要组件构成：

### 1. 钩子配置 (Hook Configuration)
位于 SKILL.md 文件中，定义了 Stop 钩子的执行逻辑和跨平台兼容性处理。

### 2. PowerShell 实现 (Windows)
check-complete.ps1 脚本提供了 Windows 平台上的完整实现，使用正则表达式进行模式匹配。

### 3. Bash 实现 (Unix/Linux)
check-complete.sh 脚本提供了类 Unix 系统上的高效实现，使用 grep 命令进行文本搜索。

**章节来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L26-L34)
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L1-L43)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 架构概览

Stop 钩子的执行架构体现了高度的跨平台兼容性和错误处理能力：

```mermaid
sequenceDiagram
participant User as 用户
participant Claude as Claude Code
participant Hook as Stop 钩子
participant PS as PowerShell
participant Bash as Bash
participant File as task_plan.md
User->>Claude : 请求停止会话
Claude->>Hook : 触发 Stop 钩子
Hook->>Hook : 检测操作系统类型
alt Windows 系统
Hook->>PS : 执行 check-complete.ps1
PS->>File : 读取 task_plan.md
File-->>PS : 返回文件内容
PS->>PS : 正则表达式匹配统计
PS-->>Hook : 返回完成状态
else Unix/Linux 系统
Hook->>Bash : 执行 check-complete.sh
Bash->>File : 读取 task_plan.md
File-->>Bash : 返回文件内容
Bash->>Bash : grep 命令统计
Bash-->>Hook : 返回完成状态
end
Hook->>Claude : 根据结果允许或阻止停止
Claude-->>User : 显示相应消息
```

**图表来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L1-L43)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 详细组件分析

### Stop 钩子配置分析

Stop 钩子的配置实现了智能的跨平台检测和降级策略：

```mermaid
flowchart TD
Start([Stop 钩子触发]) --> DetectOS["检测操作系统类型<br/>OSTYPE/OS 变量"]
DetectOS --> IsWindows{"Windows 系统?<br/>msys/win32/Windows_NT"}
IsWindows --> |是| CheckPowerShell["检查 pwsh 可用性"]
CheckPowerShell --> PowerShellAvailable{"pwsh 可用?"}
PowerShellAvailable --> |是| RunPowerShell["执行 PowerShell 版本"]
PowerShellAvailable --> |否| CheckLegacyPS["检查 powershell 可用性"]
CheckLegacyPS --> LegacyAvailable{"powershell 可用?"}
LegacyAvailable --> |是| RunLegacyPS["执行传统 PowerShell 版本"]
LegacyAvailable --> |否| FallbackBash["回退到 Bash"]
IsWindows --> |否| RunBash["直接执行 Bash 版本"]
RunPowerShell --> ValidateResult["验证执行结果"]
RunLegacyPS --> ValidateResult
FallbackBash --> ValidateResult
RunBash --> ValidateResult
ValidateResult --> Complete{"任务完成?"}
Complete --> |是| AllowStop["允许停止会话"]
Complete --> |否| BlockStop["阻止停止并显示提示"]
```

**图表来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)

#### 关键特性分析

1. **智能平台检测**: 使用环境变量 `$OSTYPE` 和 `$OS` 进行准确的系统识别
2. **多级降级策略**: PowerShell → 传统 PowerShell → Bash 的渐进式回退机制
3. **执行策略**: 通过 `command -v` 和条件测试确保每个可用选项都被优先使用

**章节来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)

### PowerShell 实现分析

check-complete.ps1 提供了 Windows 平台上的完整功能实现：

#### 数据结构和算法

```mermaid
classDiagram
class PowerShellChecker {
+string PlanFile
+int TOTAL
+int COMPLETE
+int IN_PROGRESS
+int PENDING
+CheckFileExists() bool
+ReadFileContent() string
+CountPhases() void
+ValidateCompletion() bool
+ExitWithCode() void
}
class RegexMatcher {
+MatchPhases(content) int
+MatchComplete(content) int
+MatchInProgress(content) int
+MatchPending(content) int
}
class PowerShellChecker {
+PlanFile : string = "task_plan.md"
+TOTAL : int = 0
+COMPLETE : int = 0
+IN_PROGRESS : int = 0
+PENDING : int = 0
}
PowerShellChecker --> RegexMatcher : 使用
```

**图表来源**
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L5-L42)

#### 处理逻辑复杂度分析

- **时间复杂度**: O(n)，其中 n 是文件大小
- **空间复杂度**: O(n)，用于存储文件内容
- **匹配算法**: 正则表达式匹配，支持精确的模式识别

#### 关键实现细节

1. **参数处理**: 支持自定义计划文件路径，默认使用 `task_plan.md`
2. **文件验证**: 使用 `Test-Path` 确保文件存在
3. **状态统计**: 使用正则表达式分别统计不同状态的阶段数量
4. **退出码策略**: 
   - 成功: `exit 0` (所有阶段完成且存在阶段)
   - 失败: `exit 1` (阶段未完成或文件不存在)

**章节来源**
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L1-L43)

### Bash 实现分析

check-complete.sh 提供了类 Unix 系统上的高效实现：

#### 数据流处理

```mermaid
flowchart LR
subgraph "输入处理"
A[命令行参数] --> B[设置默认值]
B --> C[文件存在性检查]
end
subgraph "状态统计"
C --> D[grep 统计总阶段数]
D --> E[grep 统计完成阶段数]
E --> F[grep 统计进行中阶段数]
F --> G[grep 统计待开始阶段数]
end
subgraph "决策逻辑"
G --> H{完成条件检查}
H --> |满足| I[输出完成信息]
H --> |不满足| J[输出未完成信息]
end
subgraph "输出控制"
I --> K[exit 0]
J --> L[exit 1]
end
```

**图表来源**
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L6-L44)

#### 性能优化特性

1. **管道操作**: 使用 `|| true` 确保命令链的连续性
2. **固定字符串匹配**: `-F` 参数提高匹配效率
3. **空值处理**: 使用参数扩展 `${VAR:=0}` 避免空值问题
4. **错误处理**: `2>/dev/null` 静默处理标准错误输出

**章节来源**
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

### 任务阶段验证机制

两个脚本都实现了相同的验证逻辑，确保任务完成状态的一致性：

#### 验证流程

```mermaid
flowchart TD
Start([开始验证]) --> LoadFile["加载 task_plan.md"]
LoadFile --> ParsePhases["解析阶段定义<br/>### Phase 标记"]
ParsePhases --> CountStatus["统计各状态阶段数量"]
CountStatus --> CalcComplete["计算完成阶段比例"]
CalcComplete --> CheckCondition{"满足完成条件?"}
CheckCondition --> |是| AllComplete["全部阶段完成"]
CheckCondition --> |否| NotComplete["仍有未完成阶段"]
AllComplete --> PrintSuccess["打印成功信息"]
NotComplete --> PrintWarning["打印警告信息"]
PrintSuccess --> ExitZero["退出码: 0"]
PrintWarning --> ExitOne["退出码: 1"]
```

**图表来源**
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L21-L42)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L17-L44)

#### 完成条件规则

1. **必须有阶段**: `TOTAL > 0` 确保存在可验证的阶段
2. **完全完成**: `COMPLETE == TOTAL` 表示所有阶段都已完成
3. **状态标识**: 严格匹配 `**Status:** complete/in_progress/pending` 格式

**章节来源**
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L33-L42)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L35-L44)

## 依赖关系分析

Stop 钩子的依赖关系体现了清晰的模块化设计：

```mermaid
graph TB
subgraph "外部依赖"
A[Claude Code 环境]
B[操作系统 Shell]
C[文件系统]
end
subgraph "内部组件"
D[Stop 钩子配置]
E[PowerShell 脚本]
F[Bash 脚本]
G[task_plan.md 文件]
end
subgraph "运行时环境"
H[环境变量检测]
I[权限检查]
J[路径解析]
end
A --> D
B --> H
C --> G
D --> E
D --> F
E --> G
F --> G
H --> D
I --> D
J --> D
```

**图表来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1#L9-L13)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L8-L12)

### 关键依赖点

1. **环境检测**: 依赖 `$OSTYPE`、`$OS` 环境变量进行系统识别
2. **命令可用性**: 通过 `command -v` 检查 `pwsh`、`powershell`、`bash` 的可用性
3. **文件访问**: 依赖标准文件 I/O 操作访问 `task_plan.md`
4. **路径解析**: 使用 `${CLAUDE_PLUGIN_ROOT}` 环境变量定位脚本位置

**章节来源**
- [SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)

## 性能考虑

### 跨平台性能对比

| 组件 | 执行方式 | 性能特点 | 适用场景 |
|------|----------|----------|----------|
| PowerShell | 正则表达式匹配 | 精确但较慢 | Windows 系统，需要复杂模式匹配 |
| Bash | grep 命令管道 | 快速但基础 | Unix/Linux 系统，简单文本匹配 |
| 文件 I/O | 直接读取 | 线性复杂度 | 小到中等文件大小 |

### 内存使用优化

1. **流式处理**: PowerShell 使用 `-Raw` 参数避免分块读取
2. **管道操作**: Bash 利用管道减少中间变量存储
3. **条件执行**: 只在必要时进行复杂的模式匹配

### 错误处理开销

- **早失败**: 文件不存在时立即返回错误码
- **降级执行**: 自动切换到备用执行方案
- **静默处理**: 使用 `2>/dev/null` 减少错误输出干扰

## 故障排除指南

### 常见问题诊断

#### 1. 脚本执行失败

**症状**: Stop 钩子阻止停止但没有明确错误信息

**排查步骤**:
1. 检查 `task_plan.md` 文件是否存在且格式正确
2. 验证脚本文件权限是否正确
3. 确认环境变量 `${CLAUDE_PLUGIN_ROOT}` 设置正确

**解决方案**:
- 手动运行脚本验证功能：`./scripts/check-complete.sh`
- 检查文件编码格式（UTF-8）
- 验证阶段状态标记格式

#### 2. Windows 系统兼容性问题

**症状**: PowerShell 脚本无法执行

**排查步骤**:
1. 检查 PowerShell 执行策略设置
2. 验证 `pwsh` 和 `powershell` 命令可用性
3. 确认 Windows 版本兼容性

**解决方案**:
- 使用传统 PowerShell 兼容模式
- 检查执行策略：`Set-ExecutionPolicy -ExecutionPolicy Bypass`
- 验证系统 PowerShell 版本

#### 3. 跨平台路径问题

**症状**: 脚本找不到 `task_plan.md` 文件

**排查步骤**:
1. 检查当前工作目录
2. 验证文件路径解析
3. 确认文件权限设置

**解决方案**:
- 使用绝对路径指定文件位置
- 检查文件是否在项目根目录
- 验证文件权限和所有权

**章节来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L180-L195)
- [windows.md](file://docs/windows.md#L84-L93)

### 调试方法

#### 1. 启用详细日志

在脚本中添加调试输出：
```bash
# 添加到脚本开头
set -x  # 启用命令跟踪
echo "Debug: Current directory: $(pwd)"
echo "Debug: File path: $PLAN_FILE"
```

#### 2. 手动验证脚本功能

```bash
# 测试 PowerShell 版本
./scripts/check-complete.ps1

# 测试 Bash 版本  
./scripts/check-complete.sh

# 指定自定义文件路径
./scripts/check-complete.sh custom_task_plan.md
```

#### 3. 检查环境变量

```bash
# 验证环境变量
echo "CLAUDE_PLUGIN_ROOT: $CLAUDE_PLUGIN_ROOT"
echo "OSTYPE: $OSTYPE"
echo "OS: $OS"

# 检查命令可用性
command -v pwsh
command -v powershell  
command -v bash
```

### 最佳实践建议

1. **文件格式规范**: 确保 `task_plan.md` 使用标准的 Markdown 格式
2. **状态标记一致性**: 所有阶段状态必须使用统一的标记格式
3. **权限管理**: 确保脚本文件具有执行权限
4. **路径管理**: 始终在项目根目录运行脚本
5. **版本兼容性**: 使用最新版本的 Claude Code 和操作系统

**章节来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L1-L241)

## 结论

Stop 钩子通过精心设计的跨平台兼容性架构，为 planning-with-files 技能提供了可靠的任务完成验证机制。其核心优势包括：

### 技术优势

1. **跨平台兼容**: 智能的系统检测和降级策略确保在各种环境中都能正常工作
2. **错误处理**: 完善的错误处理机制和回退策略提高了系统的稳定性
3. **性能优化**: 针对不同平台的优化实现确保了高效的执行性能
4. **一致性保证**: PowerShell 和 Bash 实现保持相同的行为和输出格式

### 设计亮点

1. **模块化架构**: 清晰的组件分离便于维护和扩展
2. **配置驱动**: 通过 SKILL.md 配置实现灵活的钩子管理
3. **向后兼容**: 支持多种 PowerShell 版本和 Bash 环境
4. **用户友好**: 提供清晰的反馈信息和错误提示

### 应用价值

Stop 钩子不仅是一个技术实现，更是整个 planning-with-files 工作流的重要保障。它确保了复杂任务的完整性，防止了半途而废的工作被错误地标记为完成，为用户提供了一个可靠的任务管理系统。

通过这种设计，planning-with-files 技能能够在不同的开发环境中保持一致的用户体验，同时为开发者提供了强大的工具来管理复杂的多步骤任务。