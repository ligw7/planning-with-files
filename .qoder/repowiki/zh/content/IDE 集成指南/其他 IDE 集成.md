# 其他 IDE 集成

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [docs/kilocode.md](file://docs/kilocode.md)
- [docs/opencode.md](file://docs/opencode.md)
- [docs/codex.md](file://docs/codex.md)
- [docs/windows.md](file://docs/windows.md)
- [docs/installation.md](file://docs/installation.md)
- [docs/troubleshooting.md](file://docs/troubleshooting.md)
- [docs/quickstart.md](file://docs/quickstart.md)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与兼容性考量](#性能与兼容性考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向希望在多种 IDE 中使用“以文件为中心”的规划与知识管理模式（Manus 风格）的用户。文档聚焦于 Kilo Code、OpenCode、Codex 三类 IDE 的安装与配置要点，解释各自的规则格式差异与适配策略，并提供 Windows 环境下的特殊注意事项与 PowerShell 支持说明。同时给出跨平台最佳实践与常见问题排查建议，帮助你基于自身开发环境选择最合适的集成方案。

## 项目结构
该仓库为多 IDE 提供统一的技能与模板，核心由以下部分组成：
- 技能定义与钩子：位于技能目录中的 SKILL.md，定义工具权限、钩子行为与使用规则
- 模板文件：task_plan.md、findings.md、progress.md，用于生成三文件规划体系
- 脚本与示例：init-session.sh、check-complete.sh 及其 Windows 对应脚本，辅助初始化与完成校验
- 文档与安装指南：针对各 IDE 的独立文档，以及通用安装、快速开始、故障排除等文档

```mermaid
graph TB
subgraph "技能与模板"
SKILL["SKILL.md<br/>工具权限/钩子/规则"]
TPL1["task_plan.md<br/>阶段与进度"]
TPL2["findings.md<br/>研究与决策"]
TPL3["progress.md<br/>会话日志与测试"]
SH["init-session.sh / check-complete.sh"]
PS["init-session.ps1 / check-complete.ps1"]
end
subgraph "IDE 安装指南"
DOC_KC["docs/kilocode.md"]
DOC_OC["docs/opencode.md"]
DOC_CX["docs/codex.md"]
DOC_WIN["docs/windows.md"]
DOC_INST["docs/installation.md"]
DOC_QS["docs/quickstart.md"]
DOC_TR["docs/troubleshooting.md"]
end
SKILL --> TPL1
SKILL --> TPL2
SKILL --> TPL3
SKILL --> SH
SKILL --> PS
DOC_KC --> SKILL
DOC_OC --> SKILL
DOC_CX --> SKILL
DOC_WIN --> PS
DOC_INST --> SKILL
DOC_QS --> TPL1
DOC_QS --> TPL2
DOC_QS --> TPL3
DOC_TR --> SKILL
```

图表来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)
- [docs/kilocode.md](file://docs/kilocode.md#L1-L234)
- [docs/opencode.md](file://docs/opencode.md#L1-L71)
- [docs/codex.md](file://docs/codex.md#L1-L53)
- [docs/windows.md](file://docs/windows.md#L1-L140)
- [docs/installation.md](file://docs/installation.md#L1-L169)
- [docs/quickstart.md](file://docs/quickstart.md#L1-L163)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L1-L241)

章节来源
- [README.md](file://README.md#L30-L52)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)

## 核心组件
- 技能定义（SKILL.md）
  - 工具权限：允许读取、写入、编辑、执行、搜索等工具
  - 钩子行为：
    - PreToolUse：在执行写入/编辑/命令等操作前自动读取 task_plan.md，保持目标在注意力窗口
    - PostToolUse：在成功写入/编辑后提醒更新计划状态
    - Stop：停止前检查所有阶段是否完成，支持跨平台脚本调用顺序（PowerShell → PowerShell Core → Bash）
  - 使用规则：明确三文件职责、2-Action 规则、错误记录与避免重复失败等原则
- 模板文件
  - task_plan.md：阶段划分、状态管理、关键问题、决策表、错误记录
  - findings.md：需求、研究发现、技术决策、问题与资源链接、视觉/浏览器发现
  - progress.md：会话日期、阶段动作与文件变更、测试结果、错误日志、5-问重启检查
- 跨平台脚本
  - init-session.sh / check-complete.sh：Unix/macOS/WSL 环境下初始化与完成校验
  - init-session.ps1 / check-complete.ps1：Windows 下 PowerShell 脚本，与上述脚本功能一致

章节来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)

## 架构总览
下图展示三类 IDE 的集成路径与关键差异点：Kilo Code 使用规则系统；OpenCode/Codex 使用个人/项目技能；Windows 环境下通过 PowerShell 或替代方式运行脚本。

```mermaid
graph TB
subgraph "Kilo Code"
KC_RULES[".kilocode/rules/<skill>.md<br/>规则文件"]
KC_SKILL[".kilocode/skills/<skill>/<files>"]
KC_DOC["docs/kilocode.md"]
end
subgraph "OpenCode"
OC_SKILL["~/.config/opencode/skills/<skill>"]
OC_PLUG["oh-my-opencode.json<br/>禁用列表控制"]
OC_DOC["docs/opencode.md"]
end
subgraph "Codex"
CX_SKILL["~/.codex/skills/<skill>"]
CX_SUPER["superpowers 插件或 AGENTS.md 手动注入"]
CX_DOC["docs/codex.md"]
end
subgraph "Windows"
WIN_PS["PowerShell 脚本<br/>init-session.ps1 / check-complete.ps1"]
WIN_ALT["替代方案：手动复制模板"]
WIN_DOC["docs/windows.md"]
end
KC_RULES --> KC_SKILL
KC_DOC --> KC_RULES
OC_DOC --> OC_SKILL
OC_PLUG --> OC_SKILL
CX_DOC --> CX_SKILL
CX_SUPER --> CX_SKILL
WIN_DOC --> WIN_PS
WIN_ALT --> WIN_PS
```

图表来源
- [docs/kilocode.md](file://docs/kilocode.md#L1-L234)
- [docs/opencode.md](file://docs/opencode.md#L1-L71)
- [docs/codex.md](file://docs/codex.md#L1-L53)
- [docs/windows.md](file://docs/windows.md#L1-L140)

## 详细组件分析

### Kilo Code 集成
- 安装方式
  - 项目级安装：将技能目录复制到 .kilocode/skills/<skill>/，并将规则文件复制到 .kilocode/rules/<skill>.md
  - 全局安装：复制到 ~/.kilocode/skills/<skill>/ 与 ~/.kilocode/rules/<skill>.md
  - Windows：PowerShell 命令复制脚本与规则文件，并可直接运行 PowerShell 脚本进行初始化与完成校验
- 规则格式与适配
  - Kilo Code 使用 .kilocode/rules/<skill>.md 作为规则入口，内容为面向 Kilo Code 的规划指导，与 SKILL.md 的核心理念一致
  - 文件结构与脚本位置遵循 Kilo Code 的约定，确保自动加载与脚本可用
- 特定要求与限制
  - 需确保 SKILL.md 的 name 字段与目录名一致
  - Windows 用户可直接使用 PowerShell 脚本，无需额外环境
- 快速验证
  - 重启 Kilo Code 后询问代理是否具备技能，确认规则与脚本已加载

章节来源
- [docs/kilocode.md](file://docs/kilocode.md#L11-L117)
- [docs/kilocode.md](file://docs/kilocode.md#L132-L176)
- [docs/kilocode.md](file://docs/kilocode.md#L177-L234)

### OpenCode 集成
- 安装方式
  - 全局安装：将技能克隆至 ~/.config/opencode/skills/<skill>/
  - 项目安装：将技能克隆至 .opencode/skills/<skill>/
- 使用方式
  - 若安装了 obra/superpowers 插件，可通过 use_skill 工具调用
  - 未安装插件时，可手动读取 SKILL.md 获取使用说明
- oh-my-opencode 兼容性
  - 确保技能不在 disabled_skills 数组中
- 验证方法
  - 检查 SKILL.md 是否存在，确认安装路径正确

章节来源
- [docs/opencode.md](file://docs/opencode.md#L7-L64)

### Codex 集成
- 安装方式
  - 将技能克隆至 ~/.codex/skills/<skill>/
- 使用方式
  - 若安装了 superpowers 插件，可通过 use-skill 命令激活
  - 未安装插件时，可在 AGENTS.md 中添加技能说明，按提示手动读取 SKILL.md 并创建三文件
- 验证方法
  - 检查 SKILL.md 是否存在，确认安装路径正确

章节来源
- [docs/codex.md](file://docs/codex.md#L7-L46)

### Windows 环境与 PowerShell 支持
- 路径差异
  - Unix/macOS 与 Windows 的技能/插件目录存在差异，需使用正确的路径分隔符
- 脚本兼容性
  - 默认脚本为 Bash；Windows 可通过 Git Bash、WSL 或 PowerShell 运行
  - 提供 PowerShell 脚本（init-session.ps1、check-complete.ps1），可直接在 Windows 上使用
- 替代方案
  - 若无法运行脚本，可直接从 templates 目录复制模板到项目根目录
- 常见问题
  - 路径分隔符错误、行尾编码问题、权限不足等，均有对应解决方案

章节来源
- [docs/windows.md](file://docs/windows.md#L43-L124)

## 依赖关系分析
- IDE 与技能的关系
  - Kilo Code：依赖 .kilocode/rules/<skill>.md 与 .kilocode/skills/<skill>/
  - OpenCode：依赖 ~/.config/opencode/skills/<skill>/ 与 oh-my-opencode.json
  - Codex：依赖 ~/.codex/skills/<skill>/ 与可选的 superpowers 插件
- 跨平台脚本依赖
  - Stop 钩子在 Windows 上优先尝试 PowerShell，其次 PowerShell Core，最后回退到 Bash
  - 未安装 Bash 环境时，可使用 PowerShell 脚本或手动复制模板

```mermaid
flowchart TD
Start(["Stop 钩子触发"]) --> CheckOS["检测操作系统类型"]
CheckOS --> IsWin{"Windows?"}
IsWin --> |是| TryPS["尝试 PowerShell"]
TryPS --> PSOK{"PowerShell 可用?"}
PSOK --> |是| RunPS["运行 check-complete.ps1"]
PSOK --> |否| TryPWSH["尝试 PowerShell Core"]
TryPWSH --> PWSHOK{"PowerShell Core 可用?"}
PWSHOK --> |是| RunPWSH["运行 check-complete.ps1"]
PWSHOK --> |否| TryBash["尝试 Bash"]
TryBash --> BashOK{"Bash 可用?"}
BashOK --> |是| RunBash["运行 check-complete.sh"]
BashOK --> |否| ManualCopy["手动复制模板"]
IsWin --> |否| RunBash
RunPS --> End(["完成"])
RunPWSH --> End
RunBash --> End
ManualCopy --> End
```

图表来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L26-L34)

章节来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L26-L34)
- [docs/windows.md](file://docs/windows.md#L53-L81)

## 性能与兼容性考量
- 钩子触发频率与开销
  - PreToolUse 在每次写入/编辑/命令前读取 task_plan.md，建议保持文件简洁，避免过大内容进入上下文
  - PostToolUse 仅在写入/编辑成功后提醒，触发成本低
- 跨平台脚本选择
  - Windows 优先使用 PowerShell 脚本，减少环境切换成本
  - 无 Bash 环境时，使用替代方案不影响核心流程
- 三文件更新节奏
  - 严格遵守“每 2 次浏览/搜索即更新 findings.md”，防止信息丢失
  - 每完成一个阶段即更新 task_plan.md 与 progress.md，确保可追溯与可验证

章节来源
- [docs/quickstart.md](file://docs/quickstart.md#L57-L76)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L99-L114)

## 故障排除指南
- 模板缓存问题（更新后失效）
  - 解决：卸载并重新安装插件，或清理 Claude Code 缓存后重装
- 计划文件创建在错误目录
  - 解决：调用时显式指定项目路径，或在会话中先提供上下文，或在项目根创建 CLAUDE.md 指定工作目录
- 文件未在会话间持久化
  - 解决：确认文件位于项目根目录，而非技能安装目录或临时目录
- 钩子不触发
  - 解决：确认 IDE 版本满足最低要求，检查技能安装路径与 task_plan.md 是否存在，必要时启用调试模式查看加载错误
- 停止钩子阻止结束
  - 解决：检查 task_plan.md 中所有阶段状态是否为 complete，或手动覆盖完成检查
- Windows 路径/编码/权限问题
  - 解决：使用正确路径分隔符，必要时转换行尾编码，以管理员身份运行 PowerShell

章节来源
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L7-L37)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L40-L78)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L99-L129)
- [docs/troubleshooting.md](file://docs/troubleshooting.md#L180-L194)
- [docs/windows.md](file://docs/windows.md#L94-L124)

## 结论
- Kilo Code、OpenCode、Codex 三类 IDE 均可无缝集成“以文件为中心”的规划模式，核心在于正确放置规则/技能与模板，并遵循三文件更新节奏
- Windows 用户可直接使用 PowerShell 脚本，无需额外环境；若受限，可采用手动复制模板的替代方案
- 建议优先选择与自身 IDE 生态契合度高且社区支持良好的方案；如需规则驱动的 AI 行为约束，Kilo Code 更适合；如偏好个人技能管理，OpenCode/Codex 更灵活

## 附录

### 各 IDE 的规则格式差异与适配策略
- Kilo Code
  - 规则文件：.kilocode/rules/<skill>.md，内容为面向 Kilo Code 的规划指导
  - 适配策略：保持与 SKILL.md 的核心理念一致，确保自动加载与脚本可用
- OpenCode
  - 技能文件：~/.config/opencode/skills/<skill>/SKILL.md 或项目级 .opencode/skills/<skill>/SKILL.md
  - 适配策略：如使用 superpowers 插件，通过 use_skill 工具调用；否则手动读取 SKILL.md
- Codex
  - 技能文件：~/.codex/skills/<skill>/SKILL.md
  - 适配策略：通过 superpowers 插件或在 AGENTS.md 中手动注入，按提示创建三文件

章节来源
- [docs/kilocode.md](file://docs/kilocode.md#L1-L234)
- [docs/opencode.md](file://docs/opencode.md#L1-L71)
- [docs/codex.md](file://docs/codex.md#L1-L53)

### 跨平台最佳实践
- 统一三文件命名与模板来源，避免路径与编码差异导致的问题
- 在 Windows 上优先使用 PowerShell 脚本，减少环境依赖
- 保持 task_plan.md 精炼，PreToolUse 钩子读取高效
- 严格遵循 2-Action 规则，确保研究发现及时落盘

章节来源
- [docs/quickstart.md](file://docs/quickstart.md#L57-L76)
- [docs/windows.md](file://docs/windows.md#L127-L134)