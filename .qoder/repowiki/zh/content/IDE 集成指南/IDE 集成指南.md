# IDE 集成指南

<cite>
**本文档引用的文件**
- [README.md](file://README.md)
- [SKILL.md](file://planning-with-files/SKILL.md)
- [installation.md](file://docs/installation.md)
- [cursor.md](file://docs/cursor.md)
- [kilocode.md](file://docs/kilocode.md)
- [opencode.md](file://docs/opencode.md)
- [windows.md](file://docs/windows.md)
- [troubleshooting.md](file://docs/troubleshooting.md)
- [quickstart.md](file://docs/quickstart.md)
- [workflow.md](file://docs/workflow.md)
- [init-session.sh](file://scripts/init-session.sh)
- [check-complete.sh](file://scripts/check-complete.sh)
- [init-session.ps1](file://skills/planning-with-files/scripts/init-session.ps1)
- [check-complete.ps1](file://skills/planning-with-files/scripts/check-complete.ps1)
- [task_plan.md](file://templates/task_plan.md)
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
10. [附录](#附录)

## 简介

Planning with Files 是一个基于文件的 AI 协作工作流系统，灵感来源于价值 20 亿美元的 AI 公司 Manus 的上下文工程模式。该系统通过持久化的 Markdown 文件作为"磁盘上的工作内存"，帮助开发者在复杂的多步骤任务中保持上下文一致性。

本指南提供了多 IDE 平台的完整集成方案，包括 Claude Code 插件、Cursor、Kilocode、OpenCode 和 Codex 的安装配置方法，以及 Windows 环境的特殊注意事项和 PowerShell 支持。

## 项目结构

项目采用模块化设计，支持多种 IDE 平台：

```mermaid
graph TB
subgraph "根目录结构"
A[README.md] --> B[docs/]
A --> C[planning-with-files/]
A --> D[skills/]
A --> E[templates/]
A --> F[scripts/]
B --> B1[installation.md]
B --> B2[cursor.md]
B --> B3[kilocode.md]
B --> B4[opencode.md]
B --> B5[windows.md]
B --> B6[troubleshooting.md]
C --> C1[SKILL.md]
C --> C2[templates/]
C --> C3[scripts/]
D --> D1[planning-with-files/]
D1 --> D2[SKILL.md]
D1 --> D3[templates/]
D1 --> D4[scripts/]
E --> E1[task_plan.md]
E --> E2[findings.md]
E --> E3[progress.md]
F --> F1[init-session.sh]
F --> F2[check-complete.sh]
F --> F3[session-catchup.py]
end
```

**图表来源**
- [README.md](file://README.md#L165-L208)
- [installation.md](file://docs/installation.md#L1-L169)

**章节来源**
- [README.md](file://README.md#L165-L208)
- [installation.md](file://docs/installation.md#L1-L169)

## 核心组件

### SKILL.md 配置详解

SKILL.md 是整个系统的核心配置文件，定义了技能的元数据、工具权限和钩子机制：

```mermaid
classDiagram
class SKILL配置 {
+名称 : planning-with-files
+版本 : 2.3.0
+描述 : 实现 Manus 风格的文件规划
+可被用户调用 : true
+允许工具 : Read, Write, Edit, Bash, Glob, Grep, WebFetch, WebSearch
+钩子 : PreToolUse, PostToolUse, Stop
}
class 钩子机制 {
+PreToolUse : 在工具使用前读取任务计划
+PostToolUse : 在文件写入后提醒更新状态
+Stop : 在停止前验证任务完成情况
}
class 工具权限 {
+文件操作 : Read, Write, Edit
+系统操作 : Bash
+搜索功能 : Glob, Grep
+网络功能 : WebFetch, WebSearch
}
SKILL配置 --> 钩子机制
SKILL配置 --> 工具权限
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L1-L35)

### 模板系统

系统提供三个核心模板文件，每个都有特定用途：

| 模板文件 | 用途 | 关键特性 | 更新时机 |
|----------|------|----------|----------|
| task_plan.md | 任务计划跟踪 | 阶段状态管理、决策记录、错误追踪 | 创建时、阶段完成后、重大决策前 |
| findings.md | 研究发现存储 | 多模态内容捕获、技术决策记录 | 发现新信息时、每两次浏览后 |
| progress.md | 进度日志记录 | 会话时间线、测试结果、错误日志 | 阶段完成后、遇到错误时 |

**章节来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L97-L141)
- [task_plan.md](file://templates/task_plan.md#L1-L133)
- [findings.md](file://templates/findings.md#L1-L96)
- [progress.md](file://templates/progress.md#L1-L115)

## 架构概览

系统采用插件化架构，支持多种 IDE 平台：

```mermaid
graph TB
subgraph "IDE 平台层"
A[Claude Code] --> A1[插件系统]
B[Cursor] --> B1[规则系统]
C[Kilocode] --> C1[规则系统]
D[OpenCode] --> D1[技能系统]
E[Codex] --> E1[个人技能]
end
subgraph "核心技能层"
F[planning-with-files SKILL.md]
F --> F1[钩子机制]
F --> F2[模板系统]
F --> F3[脚本系统]
end
subgraph "文件系统层"
G[task_plan.md]
H[findings.md]
I[progress.md]
J[模板文件]
K[辅助脚本]
end
A1 --> F
B1 --> F
C1 --> F
D1 --> F
E1 --> F
F --> G
F --> H
F --> I
F --> J
F --> K
```

**图表来源**
- [README.md](file://README.md#L30-L38)
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

## 详细组件分析

### Claude Code 插件安装与配置

Claude Code 提供最完整的插件支持，包括自动钩子机制：

#### 安装步骤

1. **快速安装**（推荐）
```bash
/plugin marketplace add OthmanAdi/planning-with-files
/plugin install planning-with-files@planning-with-files
```

2. **手动安装选项**
```bash
# 克隆到插件目录
mkdir -p .claude/plugins
git clone https://github.com/OthmanAdi/planning-with-files.git .claude/plugins/planning-with-files

# 或使用子模块
git submodule add https://github.com/OthmanAdi/planning-with-files.git .claude/plugins/planning-with-files
```

#### 钩子机制详解

```mermaid
sequenceDiagram
participant U as 用户
participant C as Claude Code
participant P as 插件
participant S as 脚本系统
U->>C : 执行工具调用
C->>P : PreToolUse 钩子触发
P->>S : 读取 task_plan.md
S-->>P : 返回计划内容
P-->>C : 刷新注意力窗口
C->>U : 继续执行工具调用
U->>C : 写入文件
C->>P : PostToolUse 钩子触发
P->>U : 提醒更新任务状态
```

**图表来源**
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

#### 最佳实践建议

1. **禁用自动压缩**：在 Claude Code 设置中禁用 `autoCompact` 以最大化上下文使用
2. **会话恢复**：利用 v2.2.0 新增的会话恢复功能
3. **手动触发**：使用 `/planning-with-files` 命令手动激活技能

**章节来源**
- [installation.md](file://docs/installation.md#L18-L56)
- [SKILL.md](file://planning-with-files/SKILL.md#L119-L156)

### Cursor 规则系统配置

Cursor 使用规则系统而非插件系统，功能相对简化：

#### 安装方法

1. **复制规则目录**
```bash
git clone https://github.com/OthmanAdi/planning-with-files.git
cp -r planning-with-files/.cursor .cursor
```

2. **手动创建规则文件**
在项目根目录创建 `.cursor/rules/planning-with-files.mdc` 文件

#### 规则文件格式

Cursor 规则文件采用特定格式，包含：

- 核心 3 文件规划模式
- 模板使用指导
- 错误处理协议
- 决策矩阵

#### 手动工作流程

由于缺少钩子支持，需要手动执行：

1. **创建规划文件**：开始复杂任务前先创建所有三个文件
2. **定期重读计划**：在重要决策前重新阅读任务计划
3. **手动状态检查**：在完成阶段后手动更新状态

**章节来源**
- [cursor.md](file://docs/cursor.md#L7-L76)
- [cursor.md](file://docs/cursor.md#L44-L76)

### Kilocode 集成配置

Kilocode 提供原生支持，具有完整的规则系统：

#### 安装选项

1. **项目级安装**
```bash
# Unix/Linux/macOS
mkdir -p .kilocode/skills
cp -r planning-with-files/skills/planning-with-files .kilocode/skills/

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path .kilocode\skills
Copy-Item -Recurse -Force planning-with-files\skills\planning-with-files .kilocode\skills\
```

2. **全局安装**
```bash
# Unix/Linux/macOS
mkdir -p ~/.kilocode/skills
cp -r planning-with-files/skills/planning-with-files ~/.kilocode/skills/

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path C:\Users\YourUsername\.kilocode\skills
Copy-Item -Recurse -Force planning-with-files\skills\planning-with-files C:\Users\YourUsername\.kilocode\skills\
```

#### 文件结构

```
.kilocode/skills/planning-with-files/
├── SKILL.md              # 技能定义
├── examples.md           # 实际案例
├── reference.md          # 高级参考
├── templates/            # 规划文件模板
│   ├── task_plan.md
│   ├── findings.md
│   └── progress.md
└── scripts/              # 实用脚本
    ├── init-session.sh    # Unix/Linux/macOS
    ├── check-complete.sh  # Unix/Linux/macOS
    ├── init-session.ps1  # Windows (PowerShell)
    └── check-complete.ps1 # Windows (PowerShell)
```

**章节来源**
- [kilocode.md](file://docs/kilocode.md#L11-L107)
- [kilocode.md](file://docs/kilocode.md#L132-L175)

### OpenCode 技能配置

OpenCode 支持作为个人或项目技能使用：

#### 安装方法

1. **全局安装**
```bash
mkdir -p ~/.config/opencode/skills
cd ~/.config/opencode/skills
git clone https://github.com/OthmanAdi/planning-with-files.git
```

2. **项目安装**
```bash
mkdir -p .opencode/skills
cd .opencode/skills
git clone https://github.com/OthmanAdi/planning-with-files.git
```

#### 使用方式

1. **使用 Superpowers 插件**
```bash
use_skill tool with skill_name: "planning-with-files"
```

2. **手动阅读技能文件**
```bash
cat ~/.config/opencode/skills/planning-with-files/planning-with-files/SKILL.md
```

**章节来源**
- [opencode.md](file://docs/opencode.md#L7-L64)

### Codex 个人技能配置

Codex 提供个人技能支持：

#### 安装步骤

1. **克隆到技能目录**
```bash
mkdir -p ~/.codex/skills
cd ~/.codex/skills
git clone https://github.com/OthmanAdi/planning-with-files.git
```

2. **验证安装**
```bash
ls -la ~/.codex/skills/planning-with-files/planning-with-files/SKILL.md
```

**章节来源**
- [README.md](file://README.md#L196-L207)

## 依赖关系分析

系统依赖关系图展示了各组件间的交互：

```mermaid
graph TB
subgraph "外部依赖"
A[Claude Code v2.1.0+]
B[Cursor]
C[Kilocode]
D[OpenCode]
E[Codex]
end
subgraph "内部组件"
F[SKILL.md 配置]
G[模板系统]
H[脚本系统]
I[钩子机制]
end
subgraph "文件系统"
J[task_plan.md]
K[findings.md]
L[progress.md]
end
A --> F
B --> G
C --> I
D --> H
E --> F
F --> J
F --> K
F --> L
G --> J
G --> K
G --> L
H --> J
H --> K
H --> L
```

**图表来源**
- [README.md](file://README.md#L30-L38)
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

**章节来源**
- [README.md](file://README.md#L30-L38)
- [SKILL.md](file://planning-with-files/SKILL.md#L15-L35)

## 性能考虑

### 上下文管理优化

1. **禁用自动压缩**：在 Claude Code 中禁用 `autoCompact` 可以最大化上下文使用
2. **钩子触发频率**：合理设置钩子触发时机，避免过度频繁的文件读取
3. **模板缓存**：利用模板缓存机制减少重复加载

### 文件系统优化

1. **文件大小控制**：定期清理不需要的临时文件
2. **索引优化**：使用 `Glob` 和 `Grep` 工具进行高效文件搜索
3. **并发访问**：避免多个进程同时修改同一文件

### 跨平台性能

1. **Windows PowerShell 支持**：提供原生 PowerShell 脚本替代方案
2. **路径处理**：统一使用 POSIX 风格路径，避免平台差异
3. **编码兼容性**：确保 UTF-8 编码支持

## 故障排除指南

### 常见问题及解决方案

#### 模板文件缓存问题

**问题**：更新版本后出现"模板文件未找到"错误

**解决方案**：
1. 清理重新安装
2. 手动清除 Claude Code 缓存
3. 重启 Claude Code 应用

#### 规划文件位置错误

**问题**：文件创建在错误目录

**解决方案**：
1. 指定项目路径参数
2. 在调用前添加项目上下文
3. 使用 CLAUDE.md 文件指定项目根目录

#### 钩子不触发

**问题**：PreToolUse、PostToolUse、Stop 钩子不工作

**解决方案**：
1. 检查 Claude Code 版本（需要 v2.1.0+）
2. 验证技能安装完整性
3. 检查 task_plan.md 文件是否存在

#### Windows 特定问题

**问题**：脚本执行失败或路径错误

**解决方案**：
1. 使用 Git Bash 或 WSL 执行 bash 脚本
2. 确保正确的路径分隔符
3. 检查文件换行符格式

**章节来源**
- [troubleshooting.md](file://docs/troubleshooting.md#L7-L36)
- [troubleshooting.md](file://docs/troubleshooting.md#L40-L77)
- [troubleshooting.md](file://docs/troubleshooting.md#L99-L130)
- [windows.md](file://docs/windows.md#L94-L124)

## 结论

Planning with Files 提供了一个完整的多 IDE 平台协作解决方案。通过持久化的文件系统和智能的钩子机制，它能够帮助开发者在复杂的多步骤任务中保持上下文一致性。

关键优势包括：
- **跨平台兼容性**：支持 Claude Code、Cursor、Kilocode、OpenCode、Codex
- **智能钩子系统**：自动化的上下文管理和状态跟踪
- **Windows 原生支持**：完整的 PowerShell 脚本支持
- **灵活的配置选项**：适应不同 IDE 的特定需求

建议根据具体使用场景选择合适的 IDE 平台，并遵循相应的最佳实践配置。

## 附录

### 快速启动指南

1. **选择 IDE 平台**
2. **按照对应文档完成安装**
3. **创建三个核心规划文件**
4. **开始复杂任务工作**
5. **定期更新和验证状态**

### 支持矩阵

| 功能 | Claude Code | Cursor | Kilocode | OpenCode | Codex |
|------|-------------|--------|----------|----------|-------|
| 自动钩子 | ✅ 完整支持 | ❌ 不支持 | ✅ 部分支持 | ❌ 不支持 | ❌ 不支持 |
| 模板系统 | ✅ 完整支持 | ✅ 完整支持 | ✅ 完整支持 | ✅ 完整支持 | ✅ 完整支持 |
| PowerShell 支持 | ❌ 不适用 | ❌ 不适用 | ✅ 原生支持 | ❌ 不适用 | ❌ 不适用 |
| 会话恢复 | ✅ v2.2.0+ | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 |

### 版本兼容性

- **Claude Code**: v2.1.0 及以上版本
- **Cursor**: 支持最新版本
- **Kilocode**: 支持最新版本
- **OpenCode**: 支持最新版本
- **Codex**: 支持最新版本