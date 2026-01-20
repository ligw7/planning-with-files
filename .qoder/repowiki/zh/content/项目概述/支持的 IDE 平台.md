# 支持的 IDE 平台

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [docs/installation.md](file://docs/installation.md)
- [docs/cursor.md](file://docs/cursor.md)
- [docs/kilocode.md](file://docs/kilocode.md)
- [docs/opencode.md](file://docs/opencode.md)
- [docs/codex.md](file://docs/codex.md)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md)
- [.kilocode/rules/planning-with-files.md](file://.kilocode/rules/planning-with-files.md)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与兼容性考量](#性能与兼容性考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理 Planning with Files 项目在多 IDE 平台上的支持情况与使用方法，覆盖以下平台：Claude Code（插件 + SKILL.md，完整支持）、Cursor（Rules，完整支持）、Kilocode（Rules，完整支持）、OpenCode（Personal/Project Skill，完整支持）、Codex（Personal Skill，完整支持）。文档提供各平台状态说明、安装指引链接、格式要求、集成差异、特有配置与使用技巧，并总结跨平台兼容性与最佳实践。

## 项目结构
该项目以“技能（Skill）”为核心，围绕三个规划文件（task_plan.md、findings.md、progress.md）构建可移植的工作流。不同 IDE 通过各自的“技能定义/规则文件”加载该模式，同时提供模板与脚本以实现自动化初始化与完成度校验。

```mermaid
graph TB
A["README.md<br/>平台概览与版本信息"] --> B["docs/installation.md<br/>安装总览"]
B --> C["docs/cursor.md<br/>Cursor 安装与 Rules 差异"]
B --> D["docs/kilocode.md<br/>Kilocode 安装与 Rules 差异"]
B --> E["docs/opencode.md<br/>OpenCode 安装与个人/项目技能"]
B --> F["docs/codex.md<br/>Codex 安装与个人技能"]
A --> G["skills/planning-with-files/SKILL.md<br/>技能定义含钩子与模板路径"]
A --> H["planning-with-files/SKILL.md<br/>技能定义多 IDE 模板路径说明"]
A --> I[".kilocode/rules/planning-with-files.md<br/>Kilocode 规则文件"]
G --> J["templates/<br/>task_plan.md / findings.md / progress.md"]
G --> K["scripts/<br/>init-session.sh / check-complete.sh"]
```

图表来源
- [README.md](file://README.md#L30-L208)
- [docs/installation.md](file://docs/installation.md#L1-L169)
- [docs/cursor.md](file://docs/cursor.md#L1-L145)
- [docs/kilocode.md](file://docs/kilocode.md#L1-L234)
- [docs/opencode.md](file://docs/opencode.md#L1-L71)
- [docs/codex.md](file://docs/codex.md#L1-L53)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L62-L75)
- [.kilocode/rules/planning-with-files.md](file://.kilocode/rules/planning-with-files.md#L1-L154)

章节来源
- [README.md](file://README.md#L30-L208)

## 核心组件
- 技能定义文件（SKILL.md）
  - Claude Code 插件与多 IDE 共享的技能定义，声明用户可调用、允许工具集与钩子行为（PreToolUse、PostToolUse、Stop），并指向模板与脚本位置。
  - 参考路径：[skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)、[planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L1-L35)
- 规则文件（Kilocode）
  - Kilocode 使用独立规则文件承载同样的规划原则与流程，便于全局或项目级加载。
  - 参考路径：[.kilocode/rules/planning-with-files.md](file://.kilocode/rules/planning-with-files.md#L1-L154)
- 模板文件
  - 三类规划文件模板：task_plan.md、findings.md、progress.md，用于标准化任务计划、研究发现与进度日志。
  - 参考路径：[task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)、[findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)、[progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)
- 自动化脚本
  - init-session.sh：一键初始化三个规划文件。
  - check-complete.sh：检查 task_plan.md 中所有阶段是否完成，用于停止前验证。
  - 参考路径：[init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)、[check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

章节来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [.kilocode/rules/planning-with-files.md](file://.kilocode/rules/planning-with-files.md#L1-L154)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)
- [skills/planning-with-files/scripts/init-session.sh](file://skills/planning-with-files/scripts/init-session.sh#L1-L121)
- [skills/planning-with-files/scripts/check-complete.sh](file://skills/planning-with-files/scripts/check-complete.sh#L1-L45)

## 架构总览
下图展示各 IDE 如何加载与执行该技能/规则，以及钩子与脚本在工作流中的作用。

```mermaid
graph TB
subgraph "Claude Code"
CC_Plugin["插件安装<br/>/plugin install ..."]
CC_SKILL["SKILL.md 钩子<br/>Pre/Post/Stop"]
CC_Templates["模板目录<br/>~/.claude/skills/.../templates/"]
CC_Scripts["脚本目录<br/>~/.claude/skills/.../scripts/"]
end
subgraph "Cursor"
CUR_Rules["Rules 文件<br/>.cursor/rules/planning-with-files.mdc"]
CUR_Templates["模板目录<br/>~/.cursor/skills/.../templates/"]
end
subgraph "Kilocode"
KC_Rules["规则文件<br/>.kilocode/rules/planning-with-files.md"]
KC_Skill["技能目录<br/>.kilocode/skills/planning-with-files/"]
KC_Scripts["脚本目录<br/>.kilocode/skills/.../scripts/"]
end
subgraph "OpenCode"
OC_Skill["个人/项目技能<br/>~/.config/opencode/skills/ 或 .opencode/skills/"]
end
subgraph "Codex"
CD_Skill["个人技能<br/>~/.codex/skills/"]
end
CC_Plugin --> CC_SKILL --> CC_Templates
CC_Plugin --> CC_Scripts
CUR_Rules --> CUR_Templates
KC_Rules --> KC_Skill --> KC_Scripts
OC_Skill
CD_Skill
```

图表来源
- [docs/installation.md](file://docs/installation.md#L18-L163)
- [docs/cursor.md](file://docs/cursor.md#L7-L100)
- [docs/kilocode.md](file://docs/kilocode.md#L11-L176)
- [docs/opencode.md](file://docs/opencode.md#L7-L64)
- [docs/codex.md](file://docs/codex.md#L7-L46)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L62-L75)

## 详细组件分析

### Claude Code（插件 + SKILL.md，完整支持）
- 状态与优势
  - 完整支持：自动更新、正确钩子集成、全功能支持。
  - 钩子行为：PreToolUse（读取 task_plan.md）、PostToolUse（提醒更新状态）、Stop（检查完成度）。
- 安装与验证
  - 使用插件市场添加与安装命令即可启用。
  - 启动新会话后应显示“Ready”提示，或手动输入指令触发。
- 格式与路径
  - 模板与脚本位于 Claude Code 技能根目录下的 templates 与 scripts 子目录。
  - 规划文件放置于项目根目录，而非技能安装目录。
- 特有配置与技巧
  - 建议关闭自动紧凑以最大化上下文窗口，再手动清理。
  - 使用会话恢复功能在上下文清空后自动同步上次未同步的内容。
- 跨平台兼容性
  - 脚本包含 Windows PowerShell 备选路径，确保在不同操作系统上可用。

章节来源
- [README.md](file://README.md#L30-L38)
- [docs/installation.md](file://docs/installation.md#L18-L31)
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L15-L35)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L62-L75)
- [README.md](file://README.md#L119-L156)

### Cursor（Rules，完整支持）
- 状态与限制
  - 完整支持：核心 3 文件模式、模板、规则与指导全部可用。
  - 钩子限制：PreToolUse、PostToolUse、Stop、SessionStart 为 Claude Code 特有，在 Cursor 不生效。
- 安装与使用
  - 方式一：复制 .cursor 目录到项目根。
  - 方式二：手动创建 .cursor/rules/planning-with-files.mdc 并粘贴内容。
- 手动工作流
  - 在复杂任务前先创建三个规划文件。
  - 决策前主动重读计划；阶段完成后更新 task_plan.md 与 progress.md。
  - 结束前手动检查 task_plan.md 是否全部完成。
- 特有配置与技巧
  - 将规划文件固定在分屏视图以便随时查看。
  - 明确提示“这是一个复杂任务，请使用规划模式”，避免自动检测不足导致的遗漏。
- 跨平台兼容性
  - 无钩子依赖，仅依赖本地文件与显式提示，跨平台一致性高。

章节来源
- [README.md](file://README.md#L30-L38)
- [docs/cursor.md](file://docs/cursor.md#L7-L128)
- [docs/cursor.md](file://docs/cursor.md#L130-L145)

### Kilocode（Rules，完整支持）
- 状态与优势
  - 完整支持：通过规则文件与技能目录提供一致的 Manus 式规划体验。
  - 支持全局与项目两级安装，便于跨项目复用。
- 安装与验证
  - 支持项目级与全局安装两种方式；安装后重启 IDE 并询问代理确认技能可用。
  - 可测试 PowerShell 脚本（Windows）或 Shell 脚本（Unix/Linux/macOS）以验证初始化与完成度检查。
- 格式与路径
  - 规则文件：~/.kilocode/rules/planning-with-files.md 或 .kilocode/rules/planning-with-files.md。
  - 技能目录：~/.kilocode/skills/planning-with-files/ 或 .kilocode/skills/planning-with-files/。
  - 模板与脚本位于技能目录内。
- 特有配置与技巧
  - Windows 用户可直接使用 PowerShell 脚本；Unix/Linux/macOS 使用 Shell 脚本。
  - 项目安装与全局安装均可配合 init-session.sh 与 check-complete.sh 快速启动与收尾。
- 跨平台兼容性
  - 提供统一规则文件与脚本集合，确保在不同操作系统上一致体验。

章节来源
- [README.md](file://README.md#L30-L38)
- [docs/kilocode.md](file://docs/kilocode.md#L11-L131)
- [docs/kilocode.md](file://docs/kilocode.md#L166-L234)
- [.kilocode/rules/planning-with-files.md](file://.kilocode/rules/planning-with-files.md#L1-L154)

### OpenCode（Personal/Project Skill，完整支持）
- 状态与优势
  - 完整支持：作为个人或项目技能使用，与 Superpowers 插件配合更佳。
- 安装与使用
  - 个人安装：~/.config/opencode/skills/ 下克隆仓库。
  - 项目安装：.opencode/skills/ 下克隆仓库。
  - 若使用 Superpowers 插件，可通过 use_skill 工具调用；否则可手动阅读 SKILL.md。
- 特有配置与技巧
  - 若使用 oh-my-opencode，需确保技能不在 disabled_skills 列表中。
  - 验证安装：检查 SKILL.md 是否存在。
- 跨平台兼容性
  - 通过统一技能结构与模板，保证在不同环境的一致性。

章节来源
- [README.md](file://README.md#L30-L38)
- [docs/opencode.md](file://docs/opencode.md#L7-L64)

### Codex（Personal Skill，完整支持）
- 状态与优势
  - 完整支持：作为个人技能安装于 ~/.codex/skills/。
- 安装与使用
  - 个人安装：克隆仓库至 ~/.codex/skills/。
  - 若使用 Superpowers 插件，可通过 use-skill 命令调用。
  - 未使用 Superpowers 时，可在 AGENTS.md 中加入技能说明并手动阅读 SKILL.md。
- 特有配置与技巧
  - 验证安装：检查 SKILL.md 是否存在。
- 跨平台兼容性
  - 通过统一技能结构与模板，保证在不同环境的一致性。

章节来源
- [README.md](file://README.md#L30-L38)
- [docs/codex.md](file://docs/codex.md#L7-L46)

## 依赖关系分析
- 集成差异
  - Claude Code：通过插件 + SKILL.md 加载，具备完整钩子生态，适合需要自动化提醒与完成度校验的场景。
  - Cursor/Kilocode/OpenCode/Codex：通过 Rules 或 Skill 文件加载，不包含 Claude Code 的钩子，需手动遵循流程。
- 文件与脚本依赖
  - 所有平台共享同一套模板与脚本，但路径随 IDE 而异。
  - init-session.sh 与 check-complete.sh 是关键自动化入口，分别负责初始化与完成度校验。
- 平台特定路径映射
  - Claude Code：~/.claude/skills/.../templates 与 scripts
  - Cursor：~/.cursor/skills/.../templates
  - Kilocode：~/.kilocode/skills/.../templates 与 scripts
  - OpenCode：~/.config/opencode/skills/ 或 .opencode/skills/
  - Codex：~/.codex/skills/

```mermaid
graph LR
SKILL["SKILL.md<br/>技能定义"] --> TPL["templates/<br/>task_plan.md / findings.md / progress.md"]
SKILL --> SCR["scripts/<br/>init-session.sh / check-complete.sh"]
SKILL --> Hook["钩子行为<br/>Pre/Post/Stop"]
Hook --> CC["Claude Code"]
Hook --> CUR["Cursor无钩子"]
Hook --> KC["Kilocode规则文件"]
Hook --> OC["OpenCode个人/项目技能"]
Hook --> CDX["Codex个人技能"]
```

图表来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L62-L75)
- [docs/cursor.md](file://docs/cursor.md#L22-L41)
- [docs/kilocode.md](file://docs/kilocode.md#L11-L176)
- [docs/opencode.md](file://docs/opencode.md#L7-L64)
- [docs/codex.md](file://docs/codex.md#L7-L46)

章节来源
- [skills/planning-with-files/SKILL.md](file://skills/planning-with-files/SKILL.md#L1-L35)
- [planning-with-files/SKILL.md](file://planning-with-files/SKILL.md#L62-L75)
- [docs/cursor.md](file://docs/cursor.md#L22-L41)
- [docs/kilocode.md](file://docs/kilocode.md#L11-L176)
- [docs/opencode.md](file://docs/opencode.md#L7-L64)
- [docs/codex.md](file://docs/codex.md#L7-L46)

## 性能与兼容性考量
- 钩子性能
  - Claude Code 的钩子在工具调用前后触发，读取与写入操作均通过命令执行，建议保持模板简洁以减少 I/O 开销。
- 跨平台脚本
  - init-session.sh 与 check-complete.sh 在不同平台上有对应实现；Kilocode 提供了 Windows PowerShell 脚本作为补充，确保在 Windows 上也能顺利运行。
- 模板与脚本路径
  - 各平台的模板与脚本路径不同，部署时需按平台配置正确路径，避免因路径错误导致功能不可用。
- 上下文管理
  - Cursor 无钩子，需人工重读计划与检查完成度；建议在 Cursor 中固定规划文件窗口并设置明确的检查点，以弥补自动化缺失。

## 故障排查指南
- 安装失败
  - 检查安装文档中的平台特定注意事项与验证步骤。
  - 参考：[docs/installation.md](file://docs/installation.md#L146-L169)
- Cursor 无钩子
  - 确认已按手册进行手动工作流，包括决策前重读计划、阶段完成后更新文件等。
  - 参考：[docs/cursor.md](file://docs/cursor.md#L44-L76)
- Kilocode 脚本无法执行（Windows）
  - 确认已复制 PowerShell 脚本并允许执行策略；可使用提供的测试命令验证。
  - 参考：[docs/kilocode.md](file://docs/kilocode.md#L118-L131)
- OpenCode/ Codex 技能未加载
  - 检查 SKILL.md 是否存在于预期路径；若使用 oh-my-opencode，确认未被禁用。
  - 参考：[docs/opencode.md](file://docs/opencode.md#L43-L64)、[docs/codex.md](file://docs/codex.md#L42-L46)

章节来源
- [docs/installation.md](file://docs/installation.md#L146-L169)
- [docs/cursor.md](file://docs/cursor.md#L44-L76)
- [docs/kilocode.md](file://docs/kilocode.md#L118-L131)
- [docs/opencode.md](file://docs/opencode.md#L43-L64)
- [docs/codex.md](file://docs/codex.md#L42-L46)

## 结论
Planning with Files 在五类 IDE 上均提供完整支持，但集成方式与自动化能力存在差异。Claude Code 通过插件 + SKILL.md 实现最完整的钩子生态；Cursor、Kilocode、OpenCode、Codex 则通过 Rules 或 Skill 文件提供一致的规划模式。选择平台时可根据是否需要钩子自动化、团队协作与工具链偏好进行权衡。无论采用哪种方式，三文件模板与脚本都确保了跨平台的一致性与可移植性。

## 附录

### 各平台对比与格式要求
- 平台对比
  - Claude Code：插件 + SKILL.md，完整钩子支持，推荐用于需要自动化提醒与完成度校验的场景。
  - Cursor：Rules，无钩子，需手动遵循流程。
  - Kilocode：Rules，支持全局与项目安装，提供脚本与模板。
  - OpenCode：个人/项目技能，可与 Superpowers 插件配合。
  - Codex：个人技能，适合轻量使用与快速集成。
- 格式要求
  - 三文件模板：task_plan.md、findings.md、progress.md，放置于项目根目录。
  - 模板与脚本路径随 IDE 变化，详见各平台安装文档。

章节来源
- [README.md](file://README.md#L30-L38)
- [skills/planning-with-files/templates/task_plan.md](file://skills/planning-with-files/templates/task_plan.md#L1-L133)
- [skills/planning-with-files/templates/findings.md](file://skills/planning-with-files/templates/findings.md#L1-L96)
- [skills/planning-with-files/templates/progress.md](file://skills/planning-with-files/templates/progress.md#L1-L115)
- [docs/cursor.md](file://docs/cursor.md#L79-L100)
- [docs/kilocode.md](file://docs/kilocode.md#L132-L176)
- [docs/opencode.md](file://docs/opencode.md#L7-L64)
- [docs/codex.md](file://docs/codex.md#L7-L46)