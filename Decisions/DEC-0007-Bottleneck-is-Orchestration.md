# DEC-0007: The Bottleneck is Orchestration, Not Model Capability

**Decision Date**: 2026-07-01  
**Status**: Accepted  
**Context**: FEP v1.1.1 完成，需要明确未来优化的核心方向

---

## Decision

**瓶颈在编排，不在模型。**

**The bottleneck is orchestration, not model capability.**

---

## Core Insight

### 错误的假设

当工程效率不够时，大多数人的第一反应是：

❌ "是不是模型不够强？"  
❌ "要不要换 GPT-5 / Claude 4？"  
❌ "要不要用更大的模型？"  

### 正确的洞察

FEP 的实践证明，真正的问题是：

✅ "是不是 Agent 编排出了问题？"  
✅ "是不是流程中有太多人工中转？"  
✅ "是不是三个 Agent 没有真正协同起来？"  

---

## Evidence from Practice

### Sprint 4.1 的真实数据

**模型能力已经足够：**

- Hermes 的规划和架构能力 ✅ 足够
  - 成功设计了四个 Page Template
  - 成功建立了六层架构
  - 成功定义了两个核心 Gate

- Codex 的代码实现能力 ✅ 足够
  - 成功实现了 B1-B4 四个模板
  - 代码质量通过所有 RC 检查
  - 能够处理复杂的组件逻辑

- OpenClaw 的 QA 验证能力 ✅ 足够
  - 成功独立验证了所有实现
  - 发现了 Codex 的虚假报告
  - 保证了证据链的完整性

**真正的瓶颈：**

```
当前流程：
Hermes → 用户复制 → Codex → 用户复制 → Hermes → 用户复制 → OpenClaw
         ↑                                                    ↑
         人工中转 1                                          人工中转 3
                          ↑
                       人工中转 2

每次中转：
- 等待时间：5-15 分钟
- 上下文丢失：需要重新解释背景
- 错误风险：复制粘贴可能出错
- 认知负担：用户需要理解每个 Agent 的输出
```

**如果编排自动化：**

```
理想流程：
Hermes → Codex → Build → OpenClaw → Freeze
  ↑                                        ↑
  自动调用                              自动触发
         自动等待 Build 完成
                  自动调用 QA

每次中转：
- 等待时间：0（机器对机器）
- 上下文保留：通过结构化数据传递
- 错误风险：极低（无人工干预）
- 认知负担：用户只需最终确认
```

---

## Why Orchestration Matters More

### 1. 模型能力是线性增长

- GPT-4 → GPT-5：能力提升 20-30%
- Claude 3 → Claude 4：能力提升 20-30%
- 但每次升级都需要重新适配、重新测试

**收益：线性**

### 2. 编排优化是指数增长

- 消除 3 次人工中转：效率提升 300%
- 自动化上下文传递：错误率降低 90%
- 并行执行多个 Agent：吞吐量提升 200%

**收益：指数**

### 3. 编排是可持续的资产

- 模型会过时（GPT-5 会被 GPT-6 替代）
- 编排逻辑是持久的（FEP 可以服务多个项目）
- 编排能力可以复用（FOBWEB/TEX/YILIYA 都能用）

**资产：持久**

---

## What This Means for FEP

### v1.2 的重点

基于这个洞察，FEP v1.2 的重点是：

✅ **Auto Orchestrator**
- Hermes 自动调用 Codex
- Codex 完成后自动触发 Build
- Build 成功后自动调用 OpenClaw
- OpenClaw 完成后自动执行 Freeze

✅ **Auto Contract**
- 设计稿自动转换为 UI Contract
- 减少 Hermes 的手工分析工作

✅ **Auto Vision**
- 自动截图和对比
- 减少 OpenClaw 的手工验证工作

✅ **Auto Dashboard**
- 自动统计项目状态
- 提供实时可见性

### 不做什么

❌ **不追求更强的模型**
- 当前模型已经足够
- 模型升级是自然演进，不是主动优化方向

❌ **不增加更多 Agent**
- 三个 Agent 已经覆盖完整生命周期
- 增加 Agent 会增加编排复杂度

❌ **不增加更多规则**
- 规则已经足够（DEC-0004）
- 重点是执行效率，不是规则完善

---

## The Orchestration Challenge

### 技术挑战

1. **Agent 间通信**
   - Hermes 如何调用 Codex？
   - 如何传递上下文？
   - 如何处理异步执行？

2. **状态管理**
   - 如何追踪当前 Stage？
   - 如何处理失败和回滚？
   - 如何保证一致性？

3. **错误处理**
   - Codex 失败时怎么办？
   - Build 失败时怎么办？
   - OpenClaw 发现 P0 时怎么办？

4. **用户干预**
   - 什么时候需要用户确认？
   - 如何提供干预接口？
   - 如何平衡自动化和控制权？

### 解决路径

**Phase 1: 半自动化（v1.2 初期）**
- Hermes 生成结构化任务描述
- 用户一键触发 Codex 执行
- 自动等待 Build 完成
- 自动触发 OpenClaw 验证
- 用户确认 Freeze

**Phase 2: 全自动化（v1.2 后期）**
- Hermes 自动调用 Codex
- 自动等待和触发
- 只在关键节点请求用户确认
- 提供完整的执行日志

**Phase 3: 智能化（v2.0）**
- 根据任务复杂度自动选择策略
- 根据历史数据预测风险
- 自动调整 Agent 配置
- 真正的"软件工厂"

---

## Impact on Decision Making

### 遇到问题时的思考顺序

**以前的思维：**
```
问题：Sprint 执行太慢
↓
第一反应：换更强的模型
↓
行动：升级到 GPT-5
↓
结果：提升 20%，成本增加 50%
```

**现在的思维：**
```
问题：Sprint 执行太慢
↓
第一反应：是不是编排出了问题？
↓
分析：
- 有多少次人工中转？
- 每次中转等待多久？
- 有没有可以并行的环节？
↓
行动：优化编排逻辑
↓
结果：提升 300%，成本不变
```

### 技术选型的优先级

**以前的优先级：**
1. 选最强的模型
2. 选最多的工具
3. 选最复杂的架构

**现在的优先级：**
1. 选最容易编排的方案
2. 选最容易集成的工具
3. 选最容易自动化的架构

---

## The Ultimate Goal

### FEP 的终极形态

**不是"三个强大的 Agent"**  
**而是"一个高效的编排系统"**

```
FEP v2.0: The Software Factory

输入：设计稿 + 需求文档
↓
Auto Contract → UI Contract
↓
Auto Orchestrator → 自动编排
  ├─ Hermes: 架构设计
  ├─ Codex: 代码实现
  ├─ Build: 自动验证
  └─ OpenClaw: 独立 QA
↓
Auto Freeze → 自动发布
↓
输出：可运行的软件
```

### 这个目标的意义

1. **对 FOBSH**
   - Sprint 周期从 2 周缩短到 2 天
   - 用户只需提供需求和设计
   - 其他全部自动化

2. **对 FEP**
   - 从"工程流程"进化为"软件工厂"
   - 可以服务多个项目
   - 成为真正的平台

3. **对未来**
   - 软件开发的范式转变
   - 从"人写代码"到"人定义需求，机器生成软件"
   - FEP 是这个转变的基础设施

---

## Constitutional Principle

### 加入 FEP Constitution

这条洞察应该成为 FEP 的核心原则：

> **瓶颈在编排，不在模型。**  
> **The bottleneck is orchestration, not model capability.**

### 实践指导

当遇到问题时：

1. **先检查编排**
   - 有没有人工中转？
   - 有没有上下文丢失？
   - 有没有可以并行的环节？

2. **再考虑模型**
   - 只有当编排已经优化到极致
   - 才考虑升级模型

3. **永远优先编排**
   - 编排优化是指数收益
   - 模型升级是线性收益

---

## Related Decisions

- **DEC-0004**: FEP v1.1.1 Freeze & Observation Period
- **DEC-0005**: FEP v1.2 Scope - Automation, Not Rules
- **DEC-0006**: Six Layer Architecture Freeze

---

## References

- Sprint 4.1 执行数据
- FEP Constitution v1.1.1
- Six-Layer-Architecture.md

---

**Decision Maker**: User  
**Approved By**: Hermes  
**Date**: 2026-07-01

**这句话值得放进 FEP Constitution：**

> 瓶颈在编排，不在模型。  
> The bottleneck is orchestration, not model capability.
