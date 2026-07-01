# FEP Constitution v1.1.1

**Status**: Frozen  
**Effective Date**: 2026-07-01  
**Next Review**: After 3 Sprints in observation period

---

## Core Principle

> **瓶颈在编排，不在模型。**  
> **The bottleneck is orchestration, not model capability.**

---

## Nine Principles

### 1. Three Agents, Clear Boundaries

FEP 使用三个 Agent，职责严格分离：

- **Hermes (Architect)**: 架构设计、规则定义、发布决策
- **Codex (Engineer)**: 代码实现、文档编写、证据生成
- **OpenClaw (QA)**: 独立验证、质量保证

**不可越界**：
- Hermes 绝对不写代码
- OpenClaw 绝对不修改代码
- Codex 不做架构决策

### 2. Evidence First

所有决策必须基于证据：
- 代码变更必须有 RC 报告
- 架构决策必须有 ADR
- 发布必须有 Freeze Report

**无证据 = 无决策**

### 3. Freeze Before Release

代码必须冻结后才能发布：
- 冻结 = 代码审查通过 + RC 通过 + 文档完整
- 冻结后不可修改，除非发现 P0 问题
- P0 问题需要回退冻结，重新走流程

### 4. Independent Verification

关键节点必须独立验证：
- Codex 的实现必须 OpenClaw 验证
- 不能自己验证自己
- 验证者必须有只读权限

### 5. Audit is Mandatory

发布前必须通过审计：
- E.5 Evidence Integrity Audit（证据一致性）
- E.6 Release Scope Audit（发布范围）

**审计失败 = 不可发布**

### 6. Single Purpose Release

每个发布只有一个目的：
- 不包含无关变更
- 不混入基础设施更新
- 不混入实验性代码

### 7. Orchestration Over Model

优先优化编排，而不是升级模型：
- 先检查流程是否有问题
- 再检查 Agent 协作是否顺畅
- 最后才考虑模型升级

### 8. Automation is the Goal

目标是最大化自动化：
- 减少人工中转
- 自动化上下文传递
- 自动化验证和审计

### 9. Reusable Over Custom

优先复用，而不是定制：
- FEP 提供通用框架
- 项目可以扩展，但不能 fork
- 通用改进贡献回 FEP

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

**这六层已冻结**，未来不会轻易改变。

---

## Workflow Stages

### Stage A: Development Plan
- **Owner**: Hermes
- **Input**: 需求文档、设计稿
- **Output**: Development Plan, Engineering Task
- **Gate**: 用户确认

### Stage B: Implementation
- **Owner**: Codex
- **Input**: Engineering Task
- **Output**: 代码、文档、RC 报告
- **Gate**: RC 通过

### Stage C: Architecture Review
- **Owner**: Hermes
- **Input**: 实现代码、文档
- **Output**: Review Report
- **Gate**: 架构合规

### Stage D: Independent QA
- **Owner**: OpenClaw
- **Input**: 实现代码、RC 报告
- **Output**: QA Report
- **Gate**: QA 通过

### Stage E: Freeze Report + Audit
- **Owner**: Hermes
- **Input**: 所有前序输出
- **Output**: Freeze Report, Audit Report
- **Gate**: 审计通过

### Stage F: GitHub Release
- **Owner**: Hermes
- **Input**: Freeze Report
- **Output**: Git Tag, GitHub Release
- **Gate**: 发布完成

---

## Audit Gates

### E.5 Evidence Integrity Audit

检查证据链完整性：
- Report 是否覆盖所有变更
- Git Diff 是否与 Report 一致
- Commit 是否包含所有文件
- Freeze Report 是否完整
- Release Notes 是否准确

**失败 = 不可发布**

### E.6 Release Scope Audit

检查发布范围纯净性：
- 是否混入基础设施变更
- 是否混入配置文件
- 是否混入实验性代码
- 是否混入无关文档

**失败 = 不可发布**

---

## Versioning

### Semantic Versioning

FEP 使用语义化版本：
- **Major (v2.0)**: 架构变更
- **Minor (v1.2)**: 新增能力
- **Patch (v1.1.1)**: 修复和优化

### Current Version

**v1.1.1** - Frozen (Observation Period)

---

## Amendment Process

修改 Constitution 需要：
1. 提出修正案
2. 讨论和评审
3. 记录到 Decisions/
4. 更新 Constitution
5. 通知所有项目

**冻结期间不可修改**，除非发现根本性缺陷。

---

## References

- [Six Layer Architecture](../Architecture/Six-Layer-Architecture.md)
- [Agent Boundary](../Architecture/Agent-Boundary.md)
- [Workflow](../Architecture/Workflow.md)
- [DEC-0006: Six Layer Architecture Freeze](../Decisions/DEC-0006-Six-Layer-Architecture-Freeze.md)
- [DEC-0007: Bottleneck is Orchestration](../Decisions/DEC-0007-Bottleneck-is-Orchestration.md)

---

**FEP Constitution v1.1.1**  
**Frozen - 2026-07-01**
