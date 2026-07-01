# FEP - Future Engineering Platform

**Version**: v1.1.1  
**Status**: Frozen (Observation Period)  
**Last Updated**: 2026-07-01

---

## What is FEP?

FEP 是一个**AI 驱动的软件工程平台**，定义了如何让人类与 AI Agent 协作开发软件。

它不是某个项目的工程流程，而是**可复用的工程基础设施**，可以服务于：
- FOBSH（外贸资源平台）
- FOBWEB（B2B 独立站）
- TEX（纺织供应链）
- YILIYA（品牌独立站）
- 以及未来的任何项目

---

## Core Philosophy

> **瓶颈在编排，不在模型。**  
> **The bottleneck is orchestration, not model capability.**

FEP 的核心洞察：
- 模型能力已经足够（Hermes/Codex/OpenClaw）
- 真正的瓶颈是 Agent 之间的编排
- 优化编排是指数收益，升级模型是线性收益

---

## Six Layer Architecture

```
            FEP

  Architecture Layer    ← Hermes / ADR / UI Contract / Page Framework
        │
  Workflow Layer        ← Stage A → B → C → D → E → F
        │
  Agent Layer           ← Hermes / Codex / OpenClaw（职责冻结）
        │
  Verification Layer    ← Lint → Typecheck → Build → Storybook → Vision QA
        │
  Audit Layer           ← E.5 Evidence Integrity + E.6 Release Scope
        │
  Release Layer         ← Freeze → Tag → GitHub Release
```

**这六层已经冻结**（DEC-0006），未来不会轻易改变。

---

## Three Agents

### Hermes - The Architect
- **职责**: 架构设计、规则定义、发布决策
- **能力**: 规划、审核、决策
- **限制**: 绝对不写代码

### Codex - The Engineer
- **职责**: 代码实现、文档编写、证据生成
- **能力**: 编程、测试、文档
- **限制**: 不做架构决策

### OpenClaw - The QA
- **职责**: 独立验证、质量保证
- **能力**: 测试、审计、验证
- **限制**: 只读访问，不修改代码

---

## Current Version: v1.1.1

### What's Included

✅ **九条核心原则**  
✅ **六层架构**  
✅ **三个 Agent 职责冻结**  
✅ **两个核心 Gate**
- E.5 Evidence Integrity Audit
- E.6 Release Scope Audit

✅ **完整的 Sprint 工作流**
- Stage A: Development Plan
- Stage B: Implementation
- Stage C: Architecture Review
- Stage D: Independent QA
- Stage E: Freeze Report + Audit
- Stage F: GitHub Release

### Status

**Frozen & Observation Period**（DEC-0004）

- 至少观察 3 个 Sprint
- 期间禁止新增 Gate
- 只允许修复 Bug 和优化实现

---

## Roadmap

### v1.1.1 (Current) - Frozen
- 完整的规则体系
- 六层架构
- 两个核心 Gate

### v1.2 (Next) - Automation
- **Auto Contract**: PNG → UI Contract 自动生成
- **Auto Vision**: 截图 → 视觉对比 → P0/P1/P2 判断
- **Auto Dashboard**: 自动统计 Sprint/RC/Reuse/Freeze/QA/Release
- **Auto Orchestrator**: Hermes → Codex → Build → OpenClaw → Freeze 全自动

### v2.0 (Future) - Software Factory
- 真正的软件工厂
- 输入设计稿 + 需求 → 输出可运行软件
- 完全自动化的端到端流程

---

## Repository Structure

```
FEP/
├── Constitution/           # FEP 宪法（核心原则）
│   └── FEP-Constitution.md
├── Architecture/           # 架构文档
│   ├── Six-Layer-Architecture.md
│   ├── Agent-Boundary.md
│   └── Workflow.md
├── Decisions/              # 架构决策记录
│   ├── DEC-0001-FEP-v1.0.md
│   ├── DEC-0002-Evidence-Audit.md
│   ├── DEC-0003-Release-Scope.md
│   ├── DEC-0004-FEP-v1.1.1-Freeze.md
│   ├── DEC-0005-FEP-v1.2-Scope.md
│   ├── DEC-0006-Six-Layer-Architecture-Freeze.md
│   └── DEC-0007-Bottleneck-is-Orchestration.md
├── Playbooks/              # 操作手册
├── Lessons/                # 经验教训
├── Roadmap/                # 版本路线图
│   ├── v1.1.md
│   ├── v1.1.1.md
│   └── v1.2.md
└── Metrics/                # 指标定义
```

---

## How to Use FEP

### For New Projects

1. **引用 FEP**
   - 不要复制 FEP 到你的项目
   - 在项目中引用 FEP 仓库
   - 遵循 FEP 的原则和流程

2. **适配项目需求**
   - FEP 提供通用框架
   - 项目可以定义特定的 Stage
   - 但核心原则和架构不能改变

3. **贡献回 FEP**
   - 发现通用问题 → 提交到 FEP
   - 发现项目特定问题 → 在项目内解决
   - 保持 FEP 的通用性

### For Existing Projects

如果项目已经有自己的工程流程：

1. **评估差异**
   - 对比 FEP 六层架构
   - 检查是否缺少某层
   - 检查 Agent 职责是否清晰

2. **渐进迁移**
   - 不需要一次性全部迁移
   - 可以先迁移 Audit Layer
   - 再迁移 Verification Layer
   - 最后迁移 Workflow Layer

3. **保持兼容**
   - 迁移期间保持两套流程
   - 验证新流程有效后再切换
   - 不要中断正在进行的项目

---

## Key Decisions

### Recent Decisions

- **DEC-0007**: 瓶颈在编排，不在模型
- **DEC-0006**: 六层架构冻结
- **DEC-0005**: v1.2 方向是自动化，不是规则
- **DEC-0004**: v1.1.1 冻结，进入观察期

### Decision Process

1. 发现问题或机会
2. 提出决策草案
3. 讨论和评审
4. 记录到 Decisions/
5. 更新相关文档

---

## Success Metrics

### For FEP Itself

- **项目采用率**: 多少项目在使用 FEP
- **Sprint 效率**: 平均 Sprint 周期
- **质量指标**: RC 通过率、Bug 率
- **自动化程度**: 人工中转次数

### For Projects Using FEP

- **交付速度**: 从需求到上线的时间
- **代码质量**: RC 通过率、代码复用率
- **团队协作**: Agent 协作效率
- **可维护性**: 代码可理解性、文档完整性

---

## Contributing

### What to Contribute

✅ **通用问题**
- 影响多个项目的问题
- 可以抽象为通用规则的问题
- 可以复用的工具和脚本

❌ **项目特定问题**
- 只影响单个项目的问题
- 业务逻辑相关的问题
- 项目特定的配置

### How to Contribute

1. **提 Issue**
   - 描述问题或机会
   - 说明影响范围
   - 提出初步方案

2. **提 PR**
   - 遵循 FEP 的格式
   - 提供完整的文档
   - 包含测试用例（如果适用）

3. **参与讨论**
   - 评审他人的提案
   - 提供反馈和建议
   - 帮助完善决策

---

## License

FEP 是开源的，遵循 MIT License。

可以自由使用、修改和分发，但需要保留原始版权声明。

---

## Contact

- **Maintainer**: Andy Heny
- **Email**: andy.heny@example.com
- **Repository**: https://github.com/yourusername/FEP

---

**FEP - Future Engineering Platform**  
**v1.1.1 - Frozen (Observation Period)**  
**2026-07-01**
