# DEC-0005: FEP v1.2 Scope - Automation, Not Rules

**Decision Date**: 2026-07-01  
**Status**: Accepted  
**Context**: FEP v1.1.1 已完成六层架构闭环，下一步方向需要明确

---

## Decision

**FEP v1.2 不增加规则。只增加自动化能力。**

---

## Rationale

### 当前状态

FEP v1.1.1 已经建立完整的规则体系：
- 九条核心原则
- 六层架构
- 两个核心 Gate（E.5 + E.6）
- 三个 Agent 职责冻结

**规则已经够用。**

### 为什么不再加规则

1. **边际收益递减**
   - 再加 Gate 会增加复杂度
   - 执行成本会超过收益
   - 团队会产生抵触情绪

2. **真正的瓶颈是效率**
   - 当前流程需要大量人工中转
   - Hermes → 用户 → Codex → 用户 → Hermes
   - 每次中转都是时间浪费

3. **自动化是下一个阶段**
   - 规则完善后，下一步是提升效率
   - 自动化可以让 FEP 真正可用
   - 这是从"能用"到"好用"的关键

---

## v1.2 四大自动化能力

### 1. Auto Contract

**目标**: 设计稿 → UI Contract 自动生成

**当前流程**:
```
PNG → 人工分析 → UI Contract.md
```

**v1.2 流程**:
```
PNG → Vision API → 自动提取 → UI Contract.md
```

**价值**:
- 减少 80% 的人工分析时间
- 保证 Contract 格式一致性
- 可以快速迭代设计稿

**技术路径**:
- 使用 Vision API 分析 PNG
- 提取颜色、字体、间距、布局
- 生成标准化的 UI Contract.md

---

### 2. Auto Vision

**目标**: 视觉验证自动化

**当前流程**:
```
Build → 截图 → 人工对比 → 判断 PASS/FAIL
```

**v1.2 流程**:
```
Build → 截图 → Vision Compare → 相似度计算 → P0/P1/P2 自动判断
```

**价值**:
- 消除人工对比的主观性
- 可以快速验证多个页面
- 可以集成到 CI/CD

**技术路径**:
- 使用像素对比 + 结构对比
- 计算相似度百分比
- 根据阈值自动判断 P0/P1/P2
- 生成视觉差异报告

---

### 3. Auto Dashboard

**目标**: 项目状态自动统计

**当前流程**:
```
手动查询 → 手动统计 → 手动生成报告
```

**v1.2 流程**:
```
自动查询 Git → 自动统计 → 自动生成 Dashboard
```

**统计维度**:
- Sprint 进度
- RC 通过率
- Reuse Score
- Freeze 历史
- QA 结果
- Release 频率

**价值**:
- 实时了解项目状态
- 发现潜在问题
- 为决策提供数据支持

**技术路径**:
- 解析 Git log 和 Freeze Report
- 提取关键指标
- 生成 Markdown/HTML Dashboard
- 可选：集成到飞书/Slack

---

### 4. Auto Orchestrator

**目标**: 全流程自动化编排

**当前流程**:
```
Hermes → 用户复制 → Codex → 用户复制 → Hermes → 用户复制 → OpenClaw
```

**v1.2 流程**:
```
Hermes → 自动调用 Codex → 自动 Build → 自动调用 OpenClaw → 自动 Freeze
```

**价值**:
- 消除所有人工中转
- 大幅提升效率
- 减少人为错误

**技术路径**:
- Hermes 通过 API 调用 Codex
- Codex 完成后自动触发 Build
- Build 成功后自动调用 OpenClaw
- OpenClaw 完成后自动执行 Freeze
- 全程无需用户干预

**关键挑战**:
- Agent 之间的通信协议
- 错误处理和回滚
- 状态追踪和日志
- 用户干预的时机

---

## v1.2 不包含的内容

### 明确排除

❌ **不新增 Gate**
- 当前 Gate 已经够用
- 再加会增加复杂度

❌ **不修改六层架构**
- 架构已经稳定
- 修改会破坏兼容性

❌ **不改变 Agent 职责**
- 职责边界已经清晰
- 改变会引起混乱

❌ **不新增核心原则**
- 九条原则已经足够
- 原则应该保持稳定

---

## 实施路径

### Phase 1: Auto Contract (优先级最高)

**理由**:
- 设计稿分析是最耗时的环节
- 技术难度相对较低
- 可以快速验证 Vision API 能力

**时间估算**: 2-3 周

---

### Phase 2: Auto Vision

**理由**:
- 视觉验证是质量保证的关键
- 可以消除主观判断
- 可以集成到 CI/CD

**时间估算**: 3-4 周

---

### Phase 3: Auto Dashboard

**理由**:
- 提供项目可见性
- 为决策提供数据支持
- 技术难度较低

**时间估算**: 1-2 周

---

### Phase 4: Auto Orchestrator (优先级最低)

**理由**:
- 技术难度最高
- 需要解决 Agent 通信问题
- 需要处理错误和回滚

**时间估算**: 4-6 周

---

## Impact

### 对 FOBSH 的影响

- Sprint 执行效率提升 50%+
- 人工中转时间减少 80%
- 质量保证更加客观

### 对 FEP 的影响

- 从"规则体系"进化为"自动化平台"
- 可以真正称为 "Future Engineering Platform"
- 为未来项目打下基础

### 对未来项目的影响

- FOBWEB/TEX/YILIYA 可以直接使用自动化能力
- 不需要重新实现自动化逻辑
- 可以快速启动新项目

---

## Related Decisions

- **DEC-0004**: FEP v1.1.1 Freeze & Observation Period
- **DEC-0006**: Six Layer Architecture Freeze
- **DEC-0007**: The Bottleneck is Orchestration

---

## References

- FEP Constitution v1.1.1
- 六层架构文档
- Sprint 4.1 完成报告

---

**Decision Maker**: User  
**Approved By**: Hermes  
**Date**: 2026-07-01
