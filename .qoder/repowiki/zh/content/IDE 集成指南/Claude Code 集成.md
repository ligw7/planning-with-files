# Claude Code 集成

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [installation.md](file://docs/installation.md)
- [SKILL.md](file://planning-with-files/SKILL.md)
- [quickstart.md](file://docs/quickstart.md)
- [workflow.md](file://docs/workflow.md)
- [troubleshooting.md](file://docs/troubleshooting.md)
- [reference.md](file://planning-with-files/reference.md)
- [task_plan.md](file://templates/task_plan.md)
- [findings.md](file://templates/findings.md)
- [progress.md](file://templates/progress.md)
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向在 Claude Code 中集成并使用“基于文件的规划”技能（planning-with-files），帮助你完成从安装到日常使用的全流程。该技能通过三个核心文件（task_plan.md、findings.md、progress.md）实现“外存即工作记忆”的模式，配合预/后工具调用钩子（PreToolUse、PostToolUse、Stop）自动提醒与校验，确保复杂任务在长上下文下也能保持目标清晰、进度可追踪、错误可复盘。

## 项目结构
该仓库采用“插件 + 技能 + 模板 + 脚本”的分层组织方式：
- 根目录提供 README、版本与支持列表、文档入口
- docs 提供安装、快速开始、工作流、故障排除等文档
- planning-with-files 子目录为 Claude Code 插件/技能包，包含 SKILL.md、templates、scripts
- skills/planning-with-files/scripts 提供会话初始化与完成检查脚本
- templates 提供三类文件的模板

```mermaid
graph TB
A["根目录"] --> B["docs 文档"]
A --> C["planning-with-files 技能包"]
A --> D["skills/planning-with-files 脚本"]
A --> E["templates 模板"]
C --> C1["SKILL.md"]
C --> C2["templates/"]
C --> C3["scripts/"]
D --> D1["init-session.sh"]
D --> D2["check-complete.sh"]
```

图表来源
- [README.md](file://README.md#L165-L208)
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

章节来源
- [README.md](file://README.md#L165-L208)

## 核心组件
- 插件/技能入口：SKILL.md 定义技能元数据、允许工具集、钩子系统与用户可触发能力
- 三文件体系：task_plan.md（阶段与进度）、findings.md（发现与决策）、progress.md（会话日志）
- 钩子系统：PreToolUse（读取计划）、PostToolUse（更新提醒）、Stop（完成校验）
- 辅助脚本：init-session.sh 初始化三文件；check-complete.sh 校验阶段完成度
- 模板：task_plan.md、findings.md、progress.md 提供标准结构

章节来源
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [findings.md](file://templates/findings.md#L1-L96)
- [progress.md](file://templates/progress.md#L1-L115)
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 架构总览
下图展示 Claude Code 使用该技能时的交互流程：用户发起复杂任务 → 技能自动创建/读取三文件 → PreToolUse 钩子刷新目标 → 工具调用执行 → PostToolUse 钩子提醒更新 → Stop 钩子校验完成状态。

```mermaid
sequenceDiagram
participant U as "用户"
participant CC as "Claude Code"
participant SK as "planning-with-files 技能"
participant FS as "文件系统"
U->>CC : "开始复杂任务"
CC->>SK : 触发技能自动或手动
SK->>FS : 创建/读取 task_plan.md / findings.md / progress.md
SK->>FS : PreToolUse 钩子读取 task_plan.md
U->>CC : 执行 Write/Edit/Bash 等工具调用
CC->>SK : 工具调用前触发 PreToolUse
SK-->>U : 提示“重新阅读计划以刷新目标”
CC->>SK : 工具调用后触发 PostToolUse
SK-->>U : 提醒“若完成阶段，请更新 task_plan.md 状态”
U->>FS : 更新三文件
U->>CC : 请求停止
CC->>SK : 触发 Stop 钩子
SK->>FS : check-complete.sh 检查 task_plan.md 阶段状态
SK-->>CC : 返回完成/未完成结果
CC-->>U : 允许停止或继续工作
```

图表来源
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 组件详解

### 安装与集成（Claude Code 插件）
- 快速安装（推荐）
  - 将插件市场加入并安装技能，安装完成后即可自动激活或手动调用
- 插件安装（推荐）
  - 使用内置插件市场命令添加与安装，具备自动更新与完整钩子支持
- 手动安装（多种方式）
  - 克隆到 .claude/plugins/ 目录
  - 作为子模块添加
  - 使用 --plugin-dir 指定本地路径启动
- 仅技能安装（旧版）
  - 复制 skills 子树到 ~/.claude/skills/
- 一键提取技能
  - 从发布包中提取技能到当前目录，再移动至 ~/.claude/skills/

章节来源
- [installation.md](file://docs/installation.md#L5-L169)

### SKILL.md 结构与钩子系统
- 元信息
  - 名称、版本、描述、是否用户可触发、允许工具集合
- 钩子定义
  - PreToolUse：匹配 Write|Edit|Bash|Read|Glob|Grep，在工具调用前读取 task_plan.md 前若干行，刷新注意力窗口
  - PostToolUse：匹配 Write|Edit，在写入/编辑后提醒“若完成阶段，请更新 task_plan.md 状态”
  - Stop：在停止前执行完成检查，跨平台选择 PowerShell 或 Bash 脚本
- 用户可触发
  - 支持通过 /planning-with-files 手动调用

章节来源
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)

### 三文件体系与模板
- task_plan.md：阶段与进度跟踪，包含目标、当前阶段、阶段清单、关键问题、已做决定、错误记录等
- findings.md：研究发现、技术决策、资源链接、视觉/浏览器发现等
- progress.md：会话日志、测试结果、错误时间戳、5问重启测试

章节来源
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [findings.md](file://templates/findings.md#L1-L96)
- [progress.md](file://templates/progress.md#L1-L115)

### 辅助脚本
- init-session.sh：按模板创建 task_plan.md、findings.md、progress.md，适合新会话快速初始化
- check-complete.sh：统计 task_plan.md 中阶段总数与完成数，未全部完成则阻止停止

章节来源
- [init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

### 工作流与钩子交互
- 预工具调用钩子（PreToolUse）：每次 Write/Edit/Bash 前读取 task_plan.md，防止目标漂移
- 后工具调用钩子（PostToolUse）：写入/编辑后提醒更新阶段状态
- 停止钩子（Stop）：在尝试停止前校验所有阶段完成，避免半成品结束

章节来源
- [workflow.md](file://docs/workflow.md#L115-L125)

## 依赖关系分析
- 技能依赖
  - SKILL.md 决定工具权限与钩子行为
  - templates 提供三文件结构
  - scripts 提供初始化与完成检查
- 文件依赖
  - task_plan.md 是 Stop 钩子与 PreToolUse 钩子的核心输入
  - findings.md 与 progress.md 用于记录与回溯
- 平台差异
  - Stop 钩子在 Windows 上优先尝试 pwsh/powershell，否则回退到 bash

```mermaid
graph LR
SK["SKILL.md"] --> TPL["templates/*"]
SK --> SCR["scripts/*"]
SCR --> TP["task_plan.md"]
SCR --> FD["findings.md"]
SCR --> PG["progress.md"]
SK --> H1["PreToolUse 钩子"]
SK --> H2["PostToolUse 钩子"]
SK --> H3["Stop 钩子"]
```

图表来源
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

章节来源
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- [check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 性能与优化
- 使用完整上下文窗口
  - 在 Claude Code 设置中禁用自动压缩，最大化可用上下文后再手动清理
- 钩子触发频率控制
  - PreToolUse/PostToolUse 钩子仅在特定工具调用前后触发，避免过度干预
- 文件持久化优先
  - 将大体量信息写入文件而非塞入上下文，降低 KV 缓存失效风险
- 会话恢复
  - 利用会话恢复机制在上下文清空后恢复未同步的工作

章节来源
- [README.md](file://README.md#L119-L157)
- [workflow.md](file://docs/workflow.md#L115-L125)

## 故障排除指南
- 模板缓存问题（更新后报“模板未找到”）
  - 解决：卸载后重新安装插件，或清理 Claude Code 缓存目录
- 文件创建位置错误
  - 解决：调用时显式指定项目路径，或在会话中先提供上下文
- 文件未在会话间保留
  - 解决：确认文件位于项目根目录，而非技能安装目录
- 钩子不触发
  - 解决：检查 Claude Code 版本（v2.1.0+），确认技能已正确安装，task_plan.md 存在且无 YAML 错误
- Stop 钩子阻止停止
  - 解决：检查 task_plan.md 是否全部标记为完成，必要时手动覆盖
- YAML 前言错误
  - 解决：检查缩进（仅空格）、首行格式、使用在线校验器

章节来源
- [troubleshooting.md](file://docs/troubleshooting.md#L7-L241)

## 结论
通过 SKILL.md 的钩子系统与三文件体系，Claude Code 可以在复杂任务中维持长期目标、可追踪进度与可复盘错误。推荐使用插件市场安装方式，结合 init-session.sh 快速初始化与 check-complete.sh 的完成校验，形成稳定高效的“外存即工作记忆”工作流。

## 附录

### 快速开始（5步）
- 步骤1：创建三文件（使用模板或 init-session.sh）
- 步骤2：规划阶段（task_plan.md）
- 步骤3：边做边记（findings.md、progress.md）
- 步骤4：决策前重读计划（PreToolUse 钩子自动）
- 步骤5：完成校验（Stop 钩子或脚本）

章节来源
- [quickstart.md](file://docs/quickstart.md#L7-L163)

### 参考与原理
- Manus 上下文工程原则：将文件系统作为外部内存，通过“重读计划”操控注意力，错误持久化以避免重复
- 三文件类型与职责：task_plan.md（阶段跟踪）、findings.md（发现与决策）、progress.md（会话日志）

章节来源
- [reference.md](file://planning-with-files/reference.md#L1-L219)