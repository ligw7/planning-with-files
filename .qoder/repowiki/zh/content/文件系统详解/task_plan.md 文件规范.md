# task_plan.md 文件规范

<cite>
**本文档引用的文件**
- [task_plan.md](file://templates/task_plan.md)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [README.md](file://README.md)
- [workflow.md](file://docs/workflow.md)
- [quickstart.md](file://docs/quickstart.md)
- [MIGRATION.md](file://MIGRATION.md)
- [init-session.sh](file://scripts/init-session.sh)
- [check-complete.sh](file://scripts/check-complete.sh)
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
- [findings.md](file://templates/findings.md)
- [progress.md](file://templates/progress.md)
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

task_plan.md 是"磁盘上的工作内存"的核心载体，它将AI代理的临时工作记忆转化为持久化的规划文件。这个文件遵循Manus AI公司的"上下文工程"理念，通过将重要的信息从易失性的对话上下文中转移到持久的文件系统中，解决了AI代理在复杂任务执行过程中常见的目标漂移、错误重复和上下文溢出问题。

该文件的设计基于三个核心原则：
- **文件系统即内存**：将重要信息存储在文件中而非对话上下文中
- **注意力操控**：通过钩子机制在关键时刻重新激活规划
- **错误持久化**：系统化地记录和追踪所有遇到的问题

## 项目结构

planning-with-files 项目采用模块化设计，围绕三个核心规划文件构建完整的开发工作流：

```mermaid
graph TB
subgraph "项目根目录"
A[templates/] --> B[task_plan.md]
A --> C[findings.md]
A --> D[progress.md]
E[scripts/] --> F[init-session.sh]
E --> G[check-complete.sh]
H[docs/] --> I[workflow.md]
H --> J[quickstart.md]
H --> K[MIGRATION.md]
end
subgraph "技能版本"
L[skills/] --> M[planning-with-files/]
M --> N[scripts/]
M --> O[templates/]
end
subgraph "插件版本"
P[planning-with-files/] --> Q[templates/]
P --> R[scripts/]
end
B -.-> I
C -.-> I
D -.-> I
```

**图表来源**
- [README.md](file://README.md#L165-L208)
- [workflow.md](file://docs/workflow.md#L1-L210)

**章节来源**
- [README.md](file://README.md#L165-L208)
- [workflow.md](file://docs/workflow.md#L1-L210)

## 核心组件

task_plan.md 文件由六个主要部分组成，每个部分都有明确的职责和更新时机：

### 1. 目标 (Goal)
- **职责**：定义任务的最终交付成果
- **更新时机**：创建文件时立即填写
- **格式要求**：简洁的一句话描述
- **最佳实践**：保持具体可验证

### 2. 当前阶段 (Current Phase)
- **职责**：指示当前正在执行的阶段
- **更新时机**：每次阶段开始时更新
- **格式要求**：如 "Phase 1"
- **最佳实践**：与 Phases 部分保持同步

### 3. 阶段分解 (Phases)
- **职责**：将复杂任务分解为可管理的步骤
- **更新时机**：阶段完成后更新状态
- **状态转换**：pending → in_progress → complete
- **数量要求**：3-7个逻辑阶段

### 4. 关键问题 (Key Questions)
- **职责**：记录需要回答的重要问题
- **更新时机**：发现新问题或找到答案时
- **格式要求**：编号列表形式
- **最佳实践**：与任务目标直接相关

### 5. 已做决策 (Decisions Made)
- **职责**：记录技术决策及其理由
- **更新时机**：做出重大技术选择时
- **格式要求**：决策-理由表格
- **最佳实践**：包含充分的技术背景

### 6. 遇到的错误 (Errors Encountered)
- **职责**：系统化记录所有错误
- **更新时机**：遇到任何错误时立即记录
- **格式要求**：错误-尝试次数-解决方法表格
- **最佳实践**：包含详细的解决过程

**章节来源**
- [task_plan.md](file://templates/task_plan.md#L8-L133)
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L8-L133)

## 架构概览

task_plan.md 在整个规划系统中扮演着中央协调器的角色，通过钩子机制与AI代理的工具调用流程深度集成：

```mermaid
sequenceDiagram
participant User as 用户
participant Agent as AI代理
participant Hook as 钩子系统
participant Planner as task_plan.md
participant Finder as findings.md
participant Logger as progress.md
User->>Agent : 请求复杂任务
Agent->>Planner : 创建task_plan.md
Agent->>Finder : 创建findings.md
Agent->>Logger : 创建progress.md
loop 工作循环
Agent->>Hook : PreToolUse钩子触发
Hook->>Planner : 读取并刷新目标
Agent->>Agent : 执行工具调用
Agent->>Finder : 更新研究发现
Agent->>Logger : 记录进度日志
Agent->>Hook : PostToolUse钩子触发
Hook->>Planner : 提醒更新阶段状态
end
Agent->>Hook : Stop钩子触发
Hook->>Planner : 验证所有阶段完成
Hook-->>Agent : 允许停止或继续工作
```

**图表来源**
- [workflow.md](file://docs/workflow.md#L115-L125)
- [README.md](file://README.md#L104-L116)

## 详细组件分析

### 阶段状态管理系统

阶段状态转换是task_plan.md的核心机制，确保任务执行的有序性和可追踪性：

```mermaid
stateDiagram-v2
[*] --> pending : 初始状态
pending --> in_progress : 开始阶段
in_progress --> complete : 完成阶段
complete --> pending : 新阶段开始
note right of pending
未开始的状态
- [ ] 复选框
- **Status : ** pending
end note
note right of in_progress
正在进行中的状态
- [x] 复选框
- **Status : ** in_progress
end note
note right of complete
已完成的状态
- [x] 复选框
- **Status : ** complete
end note
```

**图表来源**
- [task_plan.md](file://templates/task_plan.md#L38-L44)
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L38-L44)

#### 状态转换规则

1. **pending → in_progress**：当阶段开始执行时
   - 更新复选框状态
   - 设置阶段状态为进行中
   - 记录开始时间

2. **in_progress → complete**：当阶段完成时
   - 更新复选框状态
   - 设置阶段状态为已完成
   - 更新进度日志

3. **complete → pending**：新阶段开始时
   - 保持已完成标记
   - 为下一阶段设置pending状态

#### 决策记录格式

决策表采用标准化的两列格式，确保决策的可追溯性和可解释性：

| 决策内容 | 理由说明 |
|----------|----------|
| 技术栈选择 | 性能考虑、团队熟悉度、生态系统支持 |
| 架构模式 | 可扩展性、维护性、测试友好性 |
| 数据结构 | 存储效率、查询性能、序列化便利性 |

#### 错误追踪标准

错误记录采用四列格式，包含完整的错误处理信息：

| 错误类型 | 尝试次数 | 发生时间 | 解决方案 |
|----------|----------|----------|----------|
| FileNotFoundError | 1 | 2026-01-15 10:35 | 检查文件存在性，创建空列表 |
| JSONDecodeError | 2 | 2026-01-15 10:37 | 显式处理空文件情况 |
| TimeoutError | 3 | 2026-01-15 11:12 | 实现重试机制和超时配置 |

**章节来源**
- [task_plan.md](file://templates/task_plan.md#L86-L133)
- [task_plan.md](file://planning-with-files/templates/task_plan.md#L86-L133)

### 版本兼容性考虑

从v1.x到v2.0.0的迁移过程中，task_plan.md保持了完全的向后兼容性：

```mermaid
flowchart TD
A[v1.x 格式] --> B{是否使用新钩子?}
B --> |否| C[完全兼容]
B --> |是| D[v2.0.0 格式]
D --> E[结构化状态字段]
D --> F[增强的钩子支持]
D --> G[自动完成检查]
E --> H[check-complete.sh 脚本]
F --> I[PreToolUse/PostToolUse 钩子]
G --> J[状态自动验证]
C --> K[传统格式继续工作]
K --> L[逐步迁移到新格式]
```

**图表来源**
- [MIGRATION.md](file://MIGRATION.md#L66-L85)

**章节来源**
- [MIGRATION.md](file://MIGRATION.md#L1-L129)

## 依赖关系分析

task_plan.md 与其它规划文件形成紧密的协作关系，共同构成完整的开发工作流：

```mermaid
graph TB
subgraph "规划文件生态系统"
A[task_plan.md<br/>目标与阶段跟踪]
B[findings.md<br/>研究与决策记录]
C[progress.md<br/>会话日志与测试结果]
end
subgraph "自动化支持"
D[PreToolUse Hook<br/>自动读取规划]
E[PostToolUse Hook<br/>提醒状态更新]
F[Stop Hook<br/>完成验证]
end
subgraph "辅助工具"
G[init-session.sh<br/>初始化规划文件]
H[check-complete.sh<br/>完成状态检查]
end
A --> B
A --> C
B --> C
D --> A
E --> A
F --> A
G --> A
G --> B
G --> C
H --> A
```

**图表来源**
- [workflow.md](file://docs/workflow.md#L161-L188)
- [quickstart.md](file://docs/quickstart.md#L110-L142)

### 文件间交互关系

1. **task_plan.md ↔ findings.md**：阶段决策影响研究方向
2. **task_plan.md ↔ progress.md**：阶段状态驱动进度记录
3. **findings.md ↔ progress.md**：研究发现转化为具体行动

**章节来源**
- [workflow.md](file://docs/workflow.md#L161-L188)
- [quickstart.md](file://docs/quickstart.md#L57-L75)

## 性能考虑

### 文件大小优化

- **建议限制**：单个规划文件不超过10KB
- **压缩策略**：使用Markdown的折叠功能隐藏详细信息
- **清理机制**：定期归档已完成项目的详细记录

### 读写性能

- **写入频率**：每完成一个阶段或遇到错误时更新
- **并发安全**：文件操作采用原子写入模式
- **缓存策略**：钩子系统缓存最近读取的规划内容

### 存储效率

- **重复数据**：避免在多个文件中重复存储相同信息
- **链接引用**：使用相对路径引用共享资源
- **版本控制**：利用Git跟踪规划文件的历史变更

## 故障排除指南

### 常见问题及解决方案

#### 1. 钩子不工作
**症状**：PreToolUse/PostToolUse钩子无法自动读取规划
**原因**：文件权限或路径配置问题
**解决方案**：
- 检查task_plan.md的文件权限
- 验证文件路径是否正确
- 确认IDE插件已正确安装

#### 2. 状态检查失败
**症状**：check-complete.sh返回"任务未完成"
**原因**：状态格式不符合预期
**解决方案**：
- 使用标准格式更新状态字段
- 确保所有阶段都设置了正确的状态
- 运行脚本进行验证

#### 3. 规划文件丢失
**症状**：task_plan.md内容意外清空
**原因**：编辑器自动保存或意外删除
**解决方案**：
- 启用版本控制（Git）
- 定期备份重要规划文件
- 使用IDE的撤销功能恢复

#### 4. 会话恢复问题
**症状**：上下文重置后无法恢复工作进度
**原因**：会话数据未正确保存
**解决方案**：
- 确保在每次重要决策后更新规划文件
- 使用自动恢复功能
- 定期手动备份关键信息

**章节来源**
- [workflow.md](file://docs/workflow.md#L150-L158)
- [quickstart.md](file://docs/quickstart.md#L146-L155)

## 结论

task_plan.md 文件作为"磁盘上的工作内存"，通过其精心设计的结构和状态管理机制，为AI代理提供了可靠的长期记忆能力。它不仅解决了复杂任务执行中的目标漂移问题，还建立了系统化的错误追踪和知识管理机制。

该文件的设计体现了以下核心价值：
- **持久性**：将重要信息从易失性上下文转移到持久存储
- **可追踪性**：完整的阶段状态和错误记录
- **自动化**：通过钩子机制减少人工干预
- **兼容性**：向后兼容现有工作流程

通过遵循本文档的规范和最佳实践，开发者可以充分利用task_plan.md的强大功能，在复杂的AI代理应用中实现更高效、更可靠的工作流程。