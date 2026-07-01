# FEP Roadmap

**Last Updated**: 2026-07-01

---

## Version History

### v1.0 - Foundation (2026-07-01)
- ✅ 三 Agent 协作模型
- ✅ 六层架构定义
- ✅ Sprint 工作流
- ✅ 基本 Gate 定义

### v1.1 - Evidence Integrity (2026-07-01)
- ✅ E.5 Evidence Integrity Audit
- ✅ 证据链验证
- ✅ 自动化审计脚本

### v1.1.1 - Release Scope (2026-07-01) - Current
- ✅ E.6 Release Scope Audit
- ✅ 发布范围验证
- ✅ 九条核心原则
- ✅ 六层架构冻结

---

## Current Status: Observation Period

**Duration**: At least 3 Sprints  
**Goal**: Validate v1.1.1 stability  
**Constraints**:
- ❌ No new gates
- ❌ No architecture changes
- ✅ Bug fixes only
- ✅ Implementation optimization

**Success Criteria**:
- All gates run stably (false positive rate < 5%)
- No architectural defects found
- Three agents collaborate smoothly
- Team satisfied with current process

---

## Next Version: v1.2 - Automation

**Target**: Q3 2026  
**Theme**: Automation capabilities, not rules

### Planned Features

#### 1. Auto Contract
- **Goal**: PNG → UI Contract auto-generation
- **Technology**: Vision API
- **Impact**: Reduce 80% manual analysis time

#### 2. Auto Vision
- **Goal**: Screenshot → Visual comparison → P0/P1/P2 auto-judgment
- **Technology**: Pixel comparison + Structural comparison
- **Impact**: Eliminate subjective visual QA

#### 3. Auto Dashboard
- **Goal**: Auto statistics for Sprint/RC/Reuse/Freeze/QA/Release
- **Technology**: Git log parsing + Metrics calculation
- **Impact**: Real-time project visibility

#### 4. Auto Orchestrator
- **Goal**: Hermes → Codex → Build → OpenClaw → Freeze fully automated
- **Technology**: Agent communication protocol
- **Impact**: Eliminate all manual handoffs

### Implementation Phases

**Phase 1: Auto Contract (2-3 weeks)**
- Highest priority
- Lowest technical difficulty
- Quick validation of Vision API

**Phase 2: Auto Vision (3-4 weeks)**
- Critical for quality assurance
- Can integrate into CI/CD

**Phase 3: Auto Dashboard (1-2 weeks)**
- Provides project visibility
- Lower technical difficulty

**Phase 4: Auto Orchestrator (4-6 weeks)**
- Highest technical difficulty
- Requires agent communication protocol
- Needs error handling and rollback

---

## Future Version: v2.0 - Software Factory

**Target**: 2027  
**Theme**: True software factory

### Vision

```
Input: Design files + Requirements
↓
Auto Contract → UI Contract
↓
Auto Orchestrator → Automated orchestration
  ├─ Hermes: Architecture design
  ├─ Codex: Code implementation
  ├─ Build: Automated verification
  └─ OpenClaw: Independent QA
↓
Auto Freeze → Automated release
↓
Output: Runnable software
```

### Goals

- Sprint cycle from 2 weeks to 2 days
- User only provides requirements and design
- Everything else automated
- Serve multiple projects simultaneously

---

## Decision Log

### DEC-0004: v1.1.1 Freeze & Observation Period
- **Date**: 2026-07-01
- **Decision**: Freeze v1.1.1, observe for 3 Sprints
- **Rationale**: Gates are sufficient, need real validation

### DEC-0005: v1.2 Scope - Automation, Not Rules
- **Date**: 2026-07-01
- **Decision**: v1.2 focuses on automation capabilities
- **Rationale**: Rules are enough, efficiency is the bottleneck

### DEC-0006: Six Layer Architecture Freeze
- **Date**: 2026-07-01
- **Decision**: Six layers are frozen
- **Rationale**: Architecture is complete and validated

### DEC-0007: Bottleneck is Orchestration
- **Date**: 2026-07-01
- **Decision**: Focus on orchestration, not model upgrades
- **Rationale**: Orchestration optimization is exponential, model upgrade is linear

---

## Metrics

### FEP Success Metrics

- **Project Adoption**: Number of projects using FEP
- **Sprint Efficiency**: Average sprint cycle time
- **Quality Metrics**: RC pass rate, bug rate
- **Automation Level**: Number of manual handoffs

### Target Metrics for v1.2

- Sprint cycle: 2 weeks → 1 week
- Manual handoffs: 3 → 0
- RC pass rate: > 95%
- Automation level: > 80%

---

## Contributing

See [README.md](../README.md) for contribution guidelines.

---

**FEP Roadmap**  
**v1.1.1 - Observation Period**  
**2026-07-01**
