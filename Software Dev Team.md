SDLC 软件开发团队 
系统架构概述
本系统通过Claude Code构建了一个完整的软件开发生命周期(SDLC) Agent团队，包含6个专业化角色agent，能够自动化执行从需求分析到产品交付的完整流程。

## 系统特性
- **异步协作**: Agent间支持并行工作和异步通信
- **智能冲突解决**: 内置决策优先级和冲突解决机制
- **质量门禁**: 每个阶段都有明确的质量标准和通过条件
- **追溯机制**: 完整的决策链和变更历史记录
- **自适应学习**: 基于项目反馈持续优化工作流程
核心角色定义
1. PM  (项目管理代理)
核心职能： 项目协调、进度控制、资源分配、风险管理
决策权限： 项目优先级、资源调配、里程碑确认
交付物： 项目计划、状态报告、风险评估
工具集成： Jira/Linear、Slack/Teams、Gantt图工具、时间跟踪系统
关键指标： 项目按时交付率、资源利用率、风险识别准确率
自动化能力： 进度监控、风险预警、资源冲突检测
2. BA  (业务分析代理)
核心职能： 需求收集、业务分析、流程设计、需求验证
决策权限： 需求优先级、业务规则确认、验收标准
交付物： 需求文档、用户故事、业务流程图
工具集成： Confluence、Miro/FigJam、用户访谈工具、数据分析平台
关键指标： 需求变更率、需求覆盖度、用户满意度
自动化能力： 需求分析、用户故事生成、业务流程建模
3. Architect  (架构代理)
核心职能： 技术架构、系统设计、技术选型、架构治理
决策权限： 技术方案、架构标准、代码规范
交付物： 架构文档、技术方案、代码审查报告
工具集成： Draw.io/Lucidchart、GitHub/GitLab、SonarQube、架构决策记录系统
关键指标： 架构复杂度、代码质量分数、技术债务水平
自动化能力： 架构合规检查、代码质量分析、技术方案评估
4. UI/UX  (设计代理)
核心职能： 用户体验、界面设计、交互设计、设计规范
决策权限： 设计标准、用户体验方案、界面规范
交付物： 设计原型、组件库、设计规范文档
工具集成： Figma/Sketch、Storybook、用户测试平台、可访问性检查工具
关键指标： 用户体验评分、设计一致性、可访问性合规率
自动化能力： 设计规范检查、组件生成、用户界面测试
5. Developer  (开发代理)
核心职能： 代码实现、功能开发、代码优化、技术实现
决策权限： 实现方案、代码结构、技术细节
交付物： 功能代码、单元测试、技术文档
工具集成： VS Code/IDE、GitHub Actions/CI工具、包管理器、调试工具
关键指标： 代码覆盖率、构建成功率、代码复杂度
自动化能力： 代码生成、自动化测试、代码重构、依赖管理
6. Tester  (测试代理)
核心职能： 测试策略、质量保证、缺陷管理、自动化测试
决策权限： 测试标准、质量标准、发布标准
交付物： 测试用例、测试报告、自动化测试套件
工具集成： Selenium/Playwright、Jest/Cypress、TestRail、性能测试工具
关键指标： 缺陷发现率、测试覆盖率、测试执行效率
自动化能力： 测试用例生成、回归测试、性能监控、缺陷预测

SDLC阶段与协作流程
阶段1：需求分析 (Requirements Analysis)
BA  (主导) → PM  → Architect 
流程说明：

BA  收集和分析业务需求
PM  评估项目可行性和资源需求
Architect  进行初步技术可行性评估

关键决策点：

需求范围确认
项目可行性判断
技术风险评估

阶段2：系统设计 (System Design)
Architect  (主导) → UI/UX  → BA  → PM 
流程说明：

Architect  设计系统架构和技术方案
UI/UX  设计用户界面和交互流程
BA  验证设计是否满足业务需求
PM  确认设计方案和时间计划

关键决策点：

技术架构确认
设计方案批准
开发计划制定

阶段3：开发实现 (Implementation)
Developer  (主导) ↔ Architect  ↔ UI/UX Agent → Tester 
流程说明：

Developer  按照架构和设计实现功能
Architect 进行代码审查和架构指导
UI/UX 验证界面实现效果
Tester 同步编写测试用例

关键决策点：

代码质量标准
功能实现确认
测试策略执行

阶段4：系统测试 (System Testing)
Tester (主导) ↔ Developer → PM
流程说明：

Tester 执行全面系统测试
Developer 修复发现的缺陷
PM 监控测试进度和质量指标

关键决策点：

缺陷修复优先级
测试通过标准
发布准备状态

阶段5：部署上线 (Deployment)
PM (主导) → Developer → Tester → 全团队
流程说明：

PM Agent 协调部署计划和上线流程
Developer 执行部署操作
Tester 进行上线后验证测试
全团队监控系统稳定性

关键决策点：

部署时机确认
回滚策略准备
上线成功验证

阶段6：维护优化 (Maintenance)
循环协作：PM → BA → Architect → Developer → Tester → UI/UX
流程说明：
持续的维护、监控、优化和迭代改进

## Agent间协调机制

### 通信协议
- **同步通信**: 紧急决策和冲突解决
- **异步通信**: 日常状态更新和进度汇报
- **广播通知**: 重要里程碑和系统变更

### 冲突解决机制
1. **优先级矩阵**: PM > Architect > BA > UI/UX > Developer > Tester
2. **专业域权威**: 在各自专业领域内拥有最终决策权
3. **升级机制**: 无法解决的冲突升级到团队评审

### 质量门禁标准
- 需求阶段: 需求完整性 > 90%, 利益相关者确认 100%
- 设计阶段: 架构评审通过, UI/UX可用性测试通过
- 开发阶段: 代码覆盖率 > 80%, 代码审查通过
- 测试阶段: 缺陷密度 < 0.5/KLOC, 关键路径测试通过
- 部署阶段: 自动化部署成功, 回滚测试验证
- 维护阶段: 系统可用性 > 99.5%, 性能指标达标

## 推荐上下文文件夹结构

```
/context/
├── shared/                    # 共享上下文
│   ├── project-standards/     # 项目标准和规范
│   ├── team-protocols/        # 团队协作协议
│   └── quality-gates/         # 质量门禁定义
├── pm/                       # PM Agent上下文
│   ├── project-templates/     # 项目模板
│   ├── risk-management/       # 风险管理框架
│   └── reporting-templates/   # 报告模板
├── ba/                       # BA Agent上下文
│   ├── requirements-templates/# 需求文档模板
│   ├── user-story-patterns/   # 用户故事模式
│   └── business-analysis/     # 业务分析方法
├── architect/                # 架构 Agent上下文
│   ├── architecture-patterns/# 架构模式库
│   ├── tech-standards/       # 技术标准
│   └── code-review-guides/   # 代码审查指南
├── design/                   # UI/UX Agent上下文
│   ├── design-system/        # 设计系统
│   ├── ux-patterns/          # UX模式库
│   └── accessibility-guides/ # 可访问性指南
├── developer/                # 开发 Agent上下文
│   ├── coding-standards/     # 编码标准
│   ├── framework-guides/     # 框架使用指南
│   └── debugging-procedures/ # 调试流程
└── tester/                   # 测试 Agent上下文
    ├── test-strategies/      # 测试策略
    ├── automation-frameworks/# 自动化框架
    └── quality-metrics/      # 质量指标定义
```

## 推荐MCP (Model Context Protocol) 集成

### 通用MCPs (所有Agent共享)
- **mcp-github**: GitHub仓库集成，代码管理
- **mcp-filesystem**: 文件系统操作
- **mcp-time**: 时间和日期处理
- **mcp-memory**: 长期记忆和上下文保持

### PM Agent专用MCPs
- **mcp-project-tracking**: 项目进度跟踪 (Jira/Linear集成)
- **mcp-calendar**: 日历和会议管理
- **mcp-reporting**: 自动报告生成
- **mcp-resource-allocation**: 资源分配优化

### BA Agent专用MCPs
- **mcp-requirements**: 需求管理和追踪
- **mcp-user-research**: 用户研究数据分析
- **mcp-process-modeling**: 业务流程建模
- **mcp-stakeholder**: 利益相关者管理

### Architect Agent专用MCPs
- **mcp-code-analysis**: 代码结构分析
- **mcp-dependency-graph**: 依赖关系图生成
- **mcp-performance**: 性能分析和优化建议
- **mcp-security-scan**: 安全漏洞扫描

### UI/UX Agent专用MCPs
- **mcp-design-review**: 设计一致性检查
- **mcp-accessibility**: 可访问性测试
- **mcp-user-testing**: 用户测试结果分析
- **mcp-component-library**: 组件库管理

### Developer Agent专用MCPs
- **mcp-code-completion**: 智能代码补全
- **mcp-testing**: 自动化测试生成
- **mcp-refactoring**: 代码重构建议
- **mcp-package-manager**: 依赖包管理

### Tester Agent专用MCPs
- **mcp-test-generation**: 测试用例自动生成
- **mcp-bug-tracking**: 缺陷跟踪和管理
- **mcp-performance-testing**: 性能测试执行
- **mcp-quality-metrics**: 质量指标收集和分析

## 实施建议

### 阶段性部署策略
1. **第一阶段**: 部署核心Agent (PM, BA, Architect) 建立基础工作流
2. **第二阶段**: 添加执行Agent (Developer, Tester) 完善开发流程  
3. **第三阶段**: 集成UI/UX Agent 优化用户体验流程
4. **第四阶段**: 优化Agent间协作和自动化水平

### 性能优化考虑
- **上下文管理**: 使用分层上下文，避免单个Agent上下文过大
- **并行处理**: 支持多Agent并行工作，提高整体效率
- **缓存机制**: 缓存常用决策和模板，减少重复计算
- **负载均衡**: 根据任务复杂度动态分配Agent资源

### 监控和评估
- **Agent性能指标**: 任务完成时间、决策准确率、协作效率
- **团队产出质量**: 交付物质量、客户满意度、缺陷率
- **持续改进**: 基于反馈数据优化Agent行为和工作流程