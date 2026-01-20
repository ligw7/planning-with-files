# findings.md 文件详解

<cite>
**本文档引用的文件**
- [findings.md 模板](file://templates/findings.md)
- [findings.md 模板（技能版本）](file://planning-with-files/templates/findings.md)
- [findings.md 模板（skills 版本）](file://skills/planning-with-files/templates/findings.md)
- [README 文档](file://README.md)
- [快速开始指南](file://docs/quickstart.md)
- [工作流程图](file://docs/workflow.md)
- [任务计划模板](file://templates/task_plan.md)
- [进度日志模板](file://templates/progress.md)
- [示例文档](file://planning-with-files/examples.md)
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md)
- [技能配置文件（skills 版本）](file://skills/planning-with-files/SKILL.md)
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

findings.md 是规划与文件系统中的核心知识存储文件，它实现了"外部记忆"的概念，将易失的上下文窗口转换为持久的知识库。这个文件的设计理念源于 Meta 收购的 AI 公司 Manus 的"上下文工程"模式，通过将重要的发现和决策固化到磁盘上，确保即使在上下文重置后也能保持工作的连续性。

### 核心设计原则

- **上下文工程**：将易失的内存（上下文窗口）转换为持久的存储（文件系统）
- **2-Action 规则**：每进行两次浏览/浏览器/搜索操作后必须更新知识库
- **外部记忆**：将发现的内容从易失的对话状态转移到持久的文件中
- **系统化管理**：通过结构化的章节组织知识，便于检索和复用

## 项目结构

该仓库采用三层文件系统架构，每个文件都有明确的职责分工：

```mermaid
graph TB
subgraph "三文件系统"
TP[task_plan.md<br/>任务计划]
FD[findings.md<br/>发现记录]
PG[progress.md<br/>进度日志]
end
subgraph "模板系统"
TPL[templates/]
PWS[planning-with-files/templates/]
SKL[skills/planning-with-files/templates/]
end
subgraph "技能配置"
SK1[planning-with-files/SKILL.md]
SK2[skills/planning-with-files/SKILL.md]
end
subgraph "文档系统"
DOC[docs/]
EXM[examples/]
end
TPL --> TP
TPL --> FD
TPL --> PG
PWS --> TP
PWS --> FD
PWS --> PG
SKL --> TP
SKL --> FD
SKL --> PG
SK1 --> TP
SK1 --> FD
SK1 --> PG
SK2 --> TP
SK2 --> FD
SK2 --> PG
DOC --> SK1
DOC --> SK2
EXM --> SK1
EXM --> SK2
```

**图表来源**
- [findings.md 模板](file://templates/findings.md#L1-L96)
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md#L1-L35)

**章节来源**
- [README 文档](file://README.md#L165-L208)
- [工作流程图](file://docs/workflow.md#L161-L188)

## 核心组件

findings.md 文件包含六个核心章节，每个章节都有特定的功能和更新时机：

### 1. 需求规范（Requirements）

定义用户请求的具体需求，确保不会忘记最初的目标。

### 2. 研究发现（Research Findings）

记录从网络搜索、文档阅读或探索中获得的关键发现。

### 3. 技术决策（Technical Decisions）

存储架构和实现选择，包含详细的决策理由。

### 4. 遇到的问题（Issues Encountered）

记录遇到的问题及其解决方案。

### 5. 资源链接（Resources）

管理有用的 URL、文件路径、API 参考和文档链接。

### 6. 视觉/浏览器发现（Visual/Browser Findings）

捕获从查看图像、PDF 或浏览器结果中获得的信息。

**章节来源**
- [findings.md 模板](file://templates/findings.md#L8-L86)
- [findings.md 模板（技能版本）](file://planning-with-files/templates/findings.md#L8-L86)

## 架构概览

findings.md 在三文件系统中扮演着知识管理中心的角色，与 task_plan.md 和 progress.md 形成完整的知识管理闭环：

```mermaid
sequenceDiagram
participant User as 用户
participant AI as AI助手
participant TP as task_plan.md
participant FD as findings.md
participant PG as progress.md
User->>AI : 提出复杂任务请求
AI->>TP : 创建任务计划
AI->>FD : 创建发现记录
AI->>PG : 创建进度日志
loop 工作循环
AI->>AI : 执行工具调用
AI->>FD : 记录研究发现
AI->>FD : 更新技术决策
AI->>FD : 添加资源链接
AI->>FD : 捕获视觉信息
AI->>TP : 更新阶段状态
AI->>PG : 记录会话日志
AI->>PG : 记录测试结果
AI->>PG : 记录错误日志
end
AI->>TP : 验证完成状态
AI->>User : 交付最终成果
```

**图表来源**
- [工作流程图](file://docs/workflow.md#L28-L111)
- [快速开始指南](file://docs/quickstart.md#L51-L75)

## 详细组件分析

### 发现记录格式

findings.md 采用结构化的表格格式来组织不同类型的信息：

#### 研究发现表格
| 字段 | 类型 | 描述 | 示例 |
|------|------|------|------|
| 发现内容 | 文本 | 具体的研究发现 | Python 的 argparse 模块支持子命令 |
| 获取方式 | 文本 | 如何获得该发现 | 网络搜索、文档阅读 |
| 时间戳 | 日期 | 发现的时间 | 2026-01-15 |

#### 技术决策表格
| 决策项 | 理由 | 实施方案 | 风险评估 |
|--------|------|----------|----------|
| 技术选型 | 为什么选择该技术 | 具体的实施方案 | 可能的风险和缓解措施 |

#### 问题解决表格
| 问题类型 | 问题描述 | 尝试次数 | 解决方案 | 处理结果 |
|----------|----------|----------|----------|----------|
| 错误类型 | 具体的错误信息 | 第几次尝试 | 解决步骤 | 成功/失败 |

**章节来源**
- [findings.md 模板](file://templates/findings.md#L36-L62)
- [任务计划模板](file://templates/task_plan.md#L97-L121)

### 2-Action 规则应用实践

2-Action 规则是 findings.md 的核心更新机制，确保不会丢失重要的视觉和多模态信息：

```mermaid
flowchart TD
Start([开始工作]) --> Action1["操作 1: 浏览/搜索/查看"]
Action1 --> Action2["操作 2: 浏览/搜索/查看"]
Action2 --> Update["立即更新 findings.md"]
Update --> Action3["操作 3: 继续工作"]
Action3 --> Action4["操作 4: 浏览/搜索/查看"]
Action4 --> Update2["再次更新 findings.md"]
Update2 --> Action5["操作 5: 继续工作"]
Update --> Action3
Update2 --> Action5
style Update fill:#e1f5fe
style Update2 fill:#e1f5fe
```

**图表来源**
- [工作流程图](file://docs/workflow.md#L126-L135)
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md#L99-L102)

### 决策理由说明机制

技术决策需要包含充分的理由说明，以便未来回顾时能够理解当初的选择：

#### 决策记录模板
```
决策: [具体的技术选择]
理由: [为什么选择这个方案]
替代方案: [其他可选方案及原因]
实施细节: [具体的实现步骤]
风险评估: [可能的风险和应对措施]
```

#### 决策分类体系
- **架构决策**: 系统整体设计选择
- **技术栈决策**: 编程语言、框架选择
- **数据模型决策**: 数据结构和存储方案
- **集成决策**: 外部服务和 API 选择

**章节来源**
- [findings.md 模板](file://templates/findings.md#L36-L44)
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md#L131-L153)

### 资源链接管理系统

findings.md 提供了专门的资源管理功能，确保重要的链接不会丢失：

#### 资源分类
- **官方文档**: 官方 API 文档和指南
- **第三方库**: 相关的开源项目和库
- **示例代码**: 有用的代码示例和模板
- **工具链接**: 开发和调试工具

#### 链接格式标准
```
- [标题](URL) - 描述
- 文件路径: src/main.py, src/utils.py - 相关文件位置
- API 参考: GET /users/{id} - 接口说明
```

**章节来源**
- [findings.md 模板](file://templates/findings.md#L63-L73)

### 视觉发现捕获机制

对于从图像、PDF 或浏览器结果中获得的信息，必须立即转换为文本形式：

#### 视觉信息记录模板
```
发现类型: [截图/表单/API 响应]
具体内容: [详细的文字描述]
时间点: [何时看到的]
来源: [来自哪个页面/截图]
后续行动: [基于此信息采取的行动]
```

#### 捕获时机
- 立即捕获，不要等待
- 优先级高于其他任务
- 确保信息的准确性和完整性

**章节来源**
- [findings.md 模板](file://templates/findings.md#L75-L86)

## 依赖关系分析

findings.md 与其他文件存在紧密的依赖关系，形成完整的知识管理体系：

```mermaid
graph LR
subgraph "知识管理"
FD[findings.md]
TP[task_plan.md]
PG[progress.md]
end
subgraph "模板系统"
TPL[templates/]
SKL[skills/]
end
subgraph "自动化系统"
HOOK[Hooks]
SCRIPT[Scripts]
end
subgraph "文档系统"
DOC[docs/]
EXM[examples/]
end
TPL --> FD
SKL --> FD
HOOK --> FD
SCRIPT --> FD
DOC --> FD
EXM --> FD
FD --> TP
FD --> PG
style FD fill:#e8f5e8
style TP fill:#fff3e0
style PG fill:#f3e5f5
```

**图表来源**
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md#L15-L35)
- [工作流程图](file://docs/workflow.md#L161-L188)

### 文件间协作关系

#### 与 task_plan.md 的协作
- **互补关系**: findings.md 存储具体的技术细节，task_plan.md 存储高层次的计划
- **同步更新**: 重大技术决策需要同时更新两个文件
- **相互验证**: 通过交叉检查确保决策的一致性

#### 与 progress.md 的协作
- **时间线记录**: progress.md 记录时间顺序，findings.md 记录知识要点
- **详细程度**: progress.md 更注重过程细节，findings.md 更注重知识总结
- **互补视角**: 两者结合提供完整的工作轨迹

**章节来源**
- [快速开始指南](file://docs/quickstart.md#L51-L75)
- [工作流程图](file://docs/workflow.md#L161-L188)

## 性能考虑

### 存储效率优化

- **增量更新**: 只添加新的发现，避免重复记录
- **去重机制**: 检查是否已存在相似的发现
- **压缩存储**: 使用简洁的标记语言减少文件大小

### 检索性能优化

- **索引建立**: 为重要关键词建立索引
- **分类标签**: 使用分类标签便于快速查找
- **版本控制**: 通过 Git 追踪变更历史

### 同步性能优化

- **批量更新**: 减少频繁的小更新操作
- **冲突处理**: 设计合理的冲突解决机制
- **备份策略**: 确保数据安全和可恢复性

## 故障排除指南

### 常见问题及解决方案

#### 问题：忘记更新 2-Action 规则
**症状**: 上下文重置后丢失重要信息
**解决方案**: 
- 设置提醒机制
- 使用自动化工具检测更新频率
- 建立检查清单

#### 问题：决策理由不充分
**症状**: 未来无法理解当初的选择
**解决方案**:
- 使用标准的决策记录模板
- 包含完整的背景信息
- 记录权衡考虑的因素

#### 问题：资源链接失效
**症状**: 链接无法访问或内容变更
**解决方案**:
- 定期检查链接有效性
- 保存页面快照
- 维护备用链接

**章节来源**
- [技能配置文件（主版本）](file://planning-with-files/SKILL.md#L213-L235)
- [工作流程图](file://docs/workflow.md#L145-L158)

## 结论

findings.md 文件通过其精心设计的结构和严格的更新规则，为复杂的任务执行提供了强大的知识管理能力。它不仅是一个简单的记录工具，更是实现"外部记忆"的核心机制，确保了工作的连续性和可追溯性。

### 主要优势

1. **知识持久化**: 将易失的上下文转换为持久的知识
2. **系统化管理**: 结构化的章节组织便于检索和复用
3. **团队协作**: 标准化的格式便于团队成员共享和理解
4. **持续改进**: 通过记录错误和解决方案促进学习和改进

### 最佳实践建议

1. **严格执行 2-Action 规则**：每两次浏览/搜索后立即更新
2. **详细记录决策理由**：确保未来可以理解当初的选择
3. **维护高质量的资源链接**：定期检查和更新链接
4. **保持文件整洁**：定期整理和归档不再相关的条目
5. **建立个人知识库**：将重复出现的知识标准化和模块化

通过遵循这些原则和实践，findings.md 将成为提升工作效率和质量的有力工具。

## 附录

### 使用示例

#### 示例 1：研究任务中的应用
```
任务：研究机器学习算法的最新发展
- 每次阅读学术论文后立即记录关键发现
- 记录算法比较和性能数据
- 添加相关论文的链接和摘要
- 更新技术决策表格记录选择的算法
```

#### 示例 2：开发任务中的应用
```
任务：开发一个新的 API 接口
- 记录 API 设计决策和架构选择
- 捕获 API 文档和示例代码
- 记录遇到的技术挑战和解决方案
- 维护第三方库的使用记录
```

### 相关文档

- [快速开始指南](file://docs/quickstart.md) - 完整的操作流程
- [工作流程图](file://docs/workflow.md) - 可视化的工作流程
- [示例文档](file://planning-with-files/examples.md) - 实际应用案例
- [技能配置文件](file://planning-with-files/SKILL.md) - 技术实现细节