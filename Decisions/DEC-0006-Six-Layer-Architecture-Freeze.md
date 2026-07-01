# DEC-0006: Six Layer Architecture Freeze

**Decision Date**: 2026-07-01  
**Status**: Accepted  
**Context**: FEP v1.1.1 完成六层架构闭环，需要正式冻结

---

## Decision

**六层架构正式冻结。以后不要轻易改。**

---

## The Six Layers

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

---

## Layer Definitions

### ① Architecture Layer

**职责**: 定义"做什么"和"怎么做"

**包含**:
- Hermes（架构师角色）
- ADR（Architecture Decision Records）
- UI Contract（设计稿 → 规范文档）
- Page Framework（模板设计）
- Component API 定义

**不变原则**:
- 架构决策必须有 ADR
- UI Contract 必须先于代码实现
- Page Framework 变更必须经过 Mid Review

---

### ② Workflow Layer

**职责**: 定义"按什么顺序做"

**包含**:
- Stage A: Development Plan
- Stage B: Implementation
- Stage C: Architecture Review
- Stage D: Independent QA
- Stage E: Freeze Report + Audit
- Stage F: GitHub Release

**不变原则**:
- Stage 顺序不可跳过
- 每个 Stage 必须有明确的输入/输出
- Gate 失败必须回退修复

---

### ③ Agent Layer

**职责**: 定义"谁来做"

**包含**:
- Hermes: Architect + Release Decision（不写代码）
- Codex: Engineer（代码 + Evidence + commit）
- OpenClaw: QA（只读验证，PASS/FAIL）

**不变原则**:
- 职责边界不可越界
- Hermes 绝对禁止写代码
- OpenClaw 绝对禁止修改仓库
- Codex 失败时拆小任务，不让 Hermes 越权

---

### ④ Verification Layer

**职责**: 定义"怎么验证"

**包含**:
- Lint（代码风格）
- Typecheck（类型安全）
- Build（构建成功）
- Storybook（组件可视化）
- Vision QA（视觉验证）

**不变原则**:
- 所有检查必须通过才能进入下一阶段
- Gate 不能因为工具有 bug 就失效
- 先修工具，再过 Gate

---

### ⑤ Audit Layer

**职责**: 定义"怎么审计"

**包含**:
- E.5 Evidence Integrity Audit（证据一致性）
- E.6 Release Scope Audit（发布纯净性）

**不变原则**:
- Audit 是强制 Gate
- Audit 失败必须 Freeze Rejected
- Audit 脚本必须自动化

---

### ⑥ Release Layer

**职责**: 定义"怎么发布"

**包含**:
- Freeze（冻结代码）
- Tag（创建版本标签）
- GitHub Release（发布说明）

**不变原则**:
- 每个 Release 必须有单一目标
- Infrastructure 不混入 Feature Release
- Release Notes 必须覆盖所有变更

---

## Why Freeze

### 1. 架构已经完整

六层覆盖了软件工程的完整生命周期：
- 设计（Architecture）
- 流程（Workflow）
- 执行（Agent）
- 验证（Verification）
- 审计（Audit）
- 发布（Release）

**没有明显的缺失层。**

### 2. 层与层之间职责清晰

每层都有明确的边界：
- Architecture 定义"做什么"
- Workflow 定义"按什么顺序"
- Agent 定义"谁来做"
- Verification 定义"怎么验证"
- Audit 定义"怎么审计"
- Release 定义"怎么发布"

**没有明显的职责重叠。**

### 3. 已经通过真实验证

Sprint 4.1 已经验证了六层架构的可行性：
- B1-B4 四个模板全部冻结
- Evidence Integrity Audit 运行正常
- Release Scope Audit 运行正常
- 三个 Agent 协作顺畅

**架构设计是正确的。**

---

## What "Freeze" Means

### 允许的变化

✅ **实现细节优化**
- 改进 Audit 脚本的性能
- 优化 Verification 工具的配置
- 完善 Playbook 和文档

✅ **新增自动化能力**
- Auto Contract（v1.2）
- Auto Vision（v1.2）
- Auto Dashboard（v1.2）
- Auto Orchestrator（v1.2）

✅ **修复 Bug**
- 修复 Gate 的误报
- 修复 Agent 协作的问题
- 修复工具的缺陷

### 禁止的变化

❌ **新增层**
- 不加第七层
- 不加子层

❌ **删除层**
- 不删除任何层
- 不合并层

❌ **改变层的职责**
- Architecture 层不做 Verification
- Agent 层不做 Release Decision
- Audit 层不做 Implementation

❌ **改变层的顺序**
- 不跳过任何层
- 不调整层的顺序

---

## Exit Criteria

六层架构只有在以下情况下才能修改：

### 新增层的条件

⚠️ 发现某个生命周期阶段完全没有覆盖  
⚠️ 现有层无法承担这个职责  
⚠️ 连续 5 个 Sprint 都暴露同样的问题  

### 删除层的条件

⚠️ 发现某层完全冗余  
⚠️ 该层的职责可以完全合并到其他层  
⚠️ 删除后不会降低质量保证  

### 改变层职责的条件

⚠️ 发现层的职责定义有根本性错误  
⚠️ 实际执行中 Agent 无法遵守职责边界  
⚠️ 连续 5 个 Sprint 都暴露同样的职责冲突  

---

## Impact

### 对 FEP 的影响

- 六层架构成为 FEP 的核心骨架
- 所有未来版本都在这个框架内演进
- v1.2 的自动化能力会增强现有层，不会新增层

### 对未来项目的影响

- FOBWEB/TEX/YILIYA 可以直接复用六层架构
- 不需要重新设计工程体系
- 可以快速启动新项目

### 对团队的影响

- 团队成员可以快速理解 FEP 的结构
- 每层的职责清晰，减少沟通成本
- 新人可以快速上手

---

## Related Decisions

- **DEC-0004**: FEP v1.1.1 Freeze & Observation Period
- **DEC-0005**: FEP v1.2 Scope - Automation, Not Rules
- **DEC-0007**: The Bottleneck is Orchestration

---

## References

- FEP Constitution v1.1.1
- Six-Layer-Architecture.md
- Sprint 4.1 完成报告

---

**Decision Maker**: User  
**Approved By**: Hermes  
**Date**: 2026-07-01
