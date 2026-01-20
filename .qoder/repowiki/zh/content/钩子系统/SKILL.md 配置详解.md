# SKILL.md 配置详解

<cite>
**本文档引用的文件**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md)
- [check-complete.sh](file://planning-with-files/scripts/check-complete.sh)
- [init-session.sh](file://planning-with-files/scripts/init-session.sh)
- [session-catchup.py](file://planning-with-files/scripts/session-catchup.py)
- [task_plan.md](file://planning-with-files/templates/task_plan.md)
- [findings.md](file://planning-with-files/templates/findings.md)
- [progress.md](file://planning-with-files/templates/progress.md)
- [examples.md](file://examples/README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构概览](#项目结构概览)
3. [核心配置字段详解](#核心配置字段详解)
4. [钩子系统架构](#钩子系统架构)
5. [matcher 表达式语法](#matcher-表达式语法)
6. [命令执行机制](#命令执行机制)
7. [完整配置示例](#完整配置示例)
8. [最佳实践指南](#最佳实践指南)
9. [故障排除指南](#故障排除指南)
10. [总结](#总结)

## 简介

SKILL.md 是一个基于 YAML 格式的配置文件，用于定义技能（Skill）的行为和钩子系统。在本项目中，SKILL.md 配置文件实现了 Manus 风格的文件化规划系统，通过三个核心文件（task_plan.md、findings.md、progress.md）实现持久化的思维记忆。

该配置文件定义了技能的基本元数据、允许使用的工具集合，以及在不同生命周期阶段触发的钩子操作。钩子系统通过正则表达式匹配器（matcher）来识别特定的工具调用，并执行相应的命令操作。

## 项目结构概览

```mermaid
graph TB
subgraph "技能目录结构"
A[planning-with-files/] --> B[SKILL.md]
A --> C[scripts/]
A --> D[templates/]
C --> E[check-complete.sh]
C --> F[init-session.sh]
C --> G[session-catchup.py]
D --> H[task_plan.md]
D --> I[findings.md]
D --> J[progress.md]
end
subgraph "配置文件"
K[SKILL.md 配置] --> L[name: planning-with-files]
K --> M[version: 2.3.0]
K --> N[user-invocable: true]
K --> O[allowed-tools: 8种工具]
K --> P[hooks: 钩子系统]
end
B --> K
```

**图表来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

## 核心配置字段详解

### 基础元数据字段

#### name 字段
- **类型**: 字符串
- **必需**: 是
- **作用**: 定义技能的唯一标识名称
- **示例值**: `planning-with-files`
- **用途**: 用于技能识别和引用

#### version 字段
- **类型**: 字符串
- **必需**: 是
- **作用**: 指定技能版本号
- **示例值**: `"2.3.0"`
- **用途**: 版本管理和兼容性检查

#### description 字段
- **类型**: 字符串
- **必需**: 是
- **作用**: 技能功能描述
- **示例内容**: "Implements Manus-style file-based planning for complex tasks..."
- **用途**: 用户界面显示和技能介绍

#### user-invocable 字段
- **类型**: 布尔值
- **必需**: 是
- **作用**: 控制技能是否可以被用户直接调用
- **示例值**: `true`
- **用途**: 确保技能可以在需要时被手动触发

### 工具权限配置

#### allowed-tools 字段
- **类型**: 数组
- **必需**: 是
- **作用**: 定义技能可用的工具集合
- **支持的工具类型**:
  - `Read`: 文件读取
  - `Write`: 文件写入
  - `Edit`: 文件编辑
  - `Bash`: Bash 命令执行
  - `Glob`: 文件模式匹配
  - `Grep`: 文本搜索
  - `WebFetch`: 网页抓取
  - `WebSearch`: 网络搜索

这些工具权限决定了技能在执行过程中可以进行的操作范围。

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L2-L14)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L2-L14)

## 钩子系统架构

钩子系统是 SKILL.md 的核心功能模块，它在技能生命周期的不同阶段自动执行预定义的操作。

```mermaid
sequenceDiagram
participant User as 用户
participant Skill as 技能系统
participant Hook as 钩子系统
participant Matcher as 匹配器
participant Command as 命令执行器
User->>Skill : 执行工具调用
Skill->>Hook : 触发钩子事件
Hook->>Matcher : 检查工具类型
Matcher-->>Hook : 返回匹配结果
Hook->>Command : 执行相应命令
Command-->>Hook : 返回执行结果
Hook-->>Skill : 完成钩子处理
Skill-->>User : 继续执行
```

**图表来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)

### 钩子类型分类

#### PreToolUse 钩子
- **触发时机**: 工具使用前
- **作用**: 在执行具体工具操作之前进行准备工作
- **典型应用**: 读取任务计划文件，刷新上下文状态

#### PostToolUse 钩子
- **触发时机**: 工具使用后
- **作用**: 在工具操作完成后进行后续处理
- **典型应用**: 更新文件状态，记录操作日志

#### Stop 钩子
- **触发时机**: 技能停止时
- **作用**: 执行清理和验证操作
- **典型应用**: 检查任务完成状态，执行收尾操作

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)

## matcher 表达式语法

matcher 表达式使用正则表达式语法来匹配工具调用类型。

### 基本语法规则

#### 字符类匹配
- `Write|Edit|Bash|Read|Glob|Grep`
- 使用 `|` 连接多个工具类型
- 表示匹配其中任意一种工具类型

#### 匹配策略
- **完全匹配**: 表达式与工具名称完全一致
- **部分匹配**: 支持包含关系的匹配
- **优先级**: 更精确的匹配具有更高优先级

### 匹配器工作流程

```mermaid
flowchart TD
A[收到工具调用] --> B[提取工具名称]
B --> C{检查匹配器列表}
C --> |找到匹配| D[执行对应钩子]
C --> |无匹配| E[跳过钩子]
D --> F[执行命令]
F --> G[返回结果]
E --> G
```

**图表来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L17-L25)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L17-L25)

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L17-L25)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L17-L25)

## 命令执行机制

### 命令类型定义

#### type 字段
- **必需**: 是
- **可选值**: `command`
- **作用**: 指定钩子执行的具体类型

#### command 字段
- **必需**: 是
- **作用**: 包含要执行的 shell 命令
- **支持特性**:
  - 多行命令（使用 `|` 分隔）
  - 环境变量替换
  - 跨平台兼容性处理

### 命令执行流程

```mermaid
sequenceDiagram
participant Hook as 钩子
participant Shell as Shell环境
participant Script as 脚本
participant File as 文件系统
Hook->>Shell : 解析命令
Shell->>Script : 执行脚本
Script->>File : 访问文件
File-->>Script : 返回文件内容
Script-->>Shell : 返回执行结果
Shell-->>Hook : 命令输出
Hook-->>Hook : 处理结果
```

**图表来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L19-L34)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L19-L34)

### 跨平台兼容性

配置文件支持多种操作系统环境：

#### Windows 平台检测
- 检测 `$OSTYPE` 是否为 `msys` 或 `win32`
- 检测 `$OS` 是否为 `Windows_NT`
- 优先使用 PowerShell，回退到 Bash

#### Unix/Linux 平台
- 直接使用 Bash 执行脚本
- 支持标准的 Unix shell 语法

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L29-L34)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)

## 完整配置示例

### 基础配置模板

以下是一个完整的 SKILL.md 配置示例：

```yaml
---
name: "技能名称"
version: "1.0.0"
description: "技能功能描述"
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - WebFetch
  - WebSearch
hooks:
  PreToolUse:
    - matcher: "工具类型1|工具类型2"
      hooks:
        - type: command
          command: "执行的命令"
  PostToolUse:
    - matcher: "工具类型3|工具类型4"
      hooks:
        - type: command
          command: "另一个命令"
  Stop:
    - hooks:
        - type: command
          command: |
            if 条件判断; then
              执行命令1
            else
              执行命令2
            fi
---
```

### 实际配置分析

基于项目中的实际配置，我们可以看到以下特点：

#### 预工具使用钩子
- **匹配器**: `"Write|Edit|Bash|Read|Glob|Grep"`
- **功能**: 在工具使用前读取任务计划文件，刷新上下文状态
- **命令**: `cat task_plan.md 2>/dev/null | head -30 || true`

#### 后工具使用钩子
- **匹配器**: `"Write|Edit"`
- **功能**: 在文件写入或编辑后更新状态提示
- **命令**: 输出进度更新消息

#### 停止钩子
- **功能**: 检查任务完成状态
- **命令**: 跨平台脚本检查所有阶段是否完成

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)

## 最佳实践指南

### 钩子配置最佳实践

#### 1. 匹配器设计原则
- **精确匹配**: 优先使用精确的工具类型匹配
- **避免过度匹配**: 不要让匹配器过于宽泛，以免误触发
- **性能考虑**: 简单的匹配器比复杂的正则表达式更高效

#### 2. 命令编写规范
- **幂等性**: 确保命令可以重复执行而不产生副作用
- **错误处理**: 包含适当的错误处理和回退机制
- **跨平台兼容**: 考虑不同操作系统的差异

#### 3. 钩子组织策略
- **职责分离**: 每个钩子只负责单一功能
- **顺序重要性**: PreToolUse 通常在 PostToolUse 之前执行
- **资源管理**: 注意文件句柄和临时资源的清理

### 文件管理最佳实践

#### 1. 任务规划文件
- **创建时机**: 在任务开始前创建 task_plan.md
- **更新频率**: 每个阶段完成后及时更新
- **状态管理**: 使用标准化的状态值（pending/in_progress/complete）

#### 2. 发现记录文件
- **更新规则**: 每次发现重要信息后立即记录
- **2-Action 规则**: 每 2 次浏览/搜索后更新一次
- **内容完整性**: 确保记录的技术决策有充分的理由支撑

#### 3. 进度日志文件
- **详细程度**: 记录具体的行动步骤和时间戳
- **测试结果**: 详细记录每个测试用例的结果
- **错误追踪**: 完整记录所有遇到的问题及其解决方案

### 错误处理最佳实践

#### 1. 命令执行错误
- **静默失败**: 使用 `|| true` 避免命令失败中断整个流程
- **错误捕获**: 使用 `2>/dev/null` 隐藏不必要的错误输出
- **状态检查**: 通过退出码判断命令执行成功与否

#### 2. 文件访问错误
- **存在性检查**: 在访问文件前先检查文件是否存在
- **权限验证**: 确保有足够的权限访问目标文件
- **备份策略**: 对重要文件操作前先创建备份

#### 3. 资源清理
- **临时文件**: 及时清理临时生成的文件
- **进程管理**: 确保所有子进程正常结束
- **内存释放**: 避免内存泄漏和资源占用

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L19-L34)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L19-L34)

## 故障排除指南

### 常见问题诊断

#### 1. 钩子不触发
**可能原因**:
- 匹配器表达式不正确
- 工具类型不在 allowed-tools 列表中
- 命令执行权限不足

**解决方法**:
- 检查 matcher 表达式的语法
- 验证工具类型是否在 allowed-tools 中
- 确认脚本文件具有执行权限

#### 2. 命令执行失败
**可能原因**:
- 脚本路径不正确
- 环境变量未设置
- 跨平台兼容性问题

**解决方法**:
- 使用绝对路径或正确的相对路径
- 检查必要的环境变量
- 测试脚本在不同平台上的兼容性

#### 3. 文件访问错误
**可能原因**:
- 文件路径错误
- 权限不足
- 文件不存在

**解决方法**:
- 验证文件路径的正确性
- 检查文件权限设置
- 添加文件存在性检查

### 调试技巧

#### 1. 日志记录
- 在关键位置添加调试输出
- 记录变量的值和状态变化
- 使用时间戳标记事件发生的时间

#### 2. 逐步验证
- 将复杂命令分解为简单步骤
- 逐个验证每个步骤的正确性
- 使用最小化测试用例

#### 3. 环境隔离
- 在独立的测试环境中验证配置
- 使用容器或虚拟机进行隔离测试
- 避免影响生产环境

### 性能优化建议

#### 1. 命令优化
- 减少不必要的文件读取操作
- 使用高效的文本处理工具
- 避免长时间运行的阻塞操作

#### 2. 内存管理
- 及时释放不再使用的变量
- 避免加载过大的文件到内存
- 使用流式处理替代批量处理

#### 3. 缓存策略
- 缓存频繁访问的数据
- 使用适当的缓存失效策略
- 避免缓存过期数据

**章节来源**
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L29-L34)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L29-L34)

## 总结

SKILL.md 配置文件通过精心设计的钩子系统实现了智能化的任务管理。其核心优势包括：

### 技术特色
- **模块化设计**: 清晰的钩子分类和职责分离
- **跨平台兼容**: 支持多种操作系统环境
- **灵活配置**: 通过正则表达式实现精确的工具匹配
- **自动化程度高**: 减少人工干预，提高工作效率

### 应用价值
- **知识管理**: 通过三个核心文件实现持久化的思维记忆
- **流程标准化**: 提供标准化的工作流程和最佳实践
- **错误处理**: 完善的错误处理和恢复机制
- **可扩展性**: 易于根据具体需求进行定制和扩展

### 发展前景
随着 AI 辅助开发工具的不断发展，基于文件化规划的技能系统展现了巨大的应用潜力。通过持续优化钩子系统和扩展工具集，可以进一步提升复杂任务的处理能力和效率。

这个配置文件不仅是一个技术实现，更是现代软件开发中知识管理和流程优化的重要工具。