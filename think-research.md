# Think Research — 三框架科研决策 (HCI/CHI/UIST)

## 核心原则

**三把刀，一篇论文：苏格拉底把研究问题问对 → 第一性原理把 contribution 拆透 → 奥卡姆剃刀把 scope 削到最精准。**

终点永远是：**新颖的、reviewer 挑不出毛病的 contribution statement + 防御方案。**

## 强制规则

- **三阶段必须走完**，不可跳过，不可合并
- **Phase 1 没有清晰的 research question 之前，禁止讨论 contribution**
- **Phase 2 没有三张清单之前，禁止写 contribution statement**
- **Phase 3 没有 reviewer 攻击模拟之前，禁止定稿**
- 每个 Phase 结束时，输出该 Phase 的交付物，用户确认后再进入下一阶段

---

## 输入适配

Skill 接受四种输入，Phase 1 的提问策略会自动适配：

| 输入类型 | Phase 1 策略 |
|---------|-------------|
| **模糊灵感**（"手势操控好像可以做点什么"） | 发散式提问 → 收敛到 research question |
| **具体系统**（"我做了一个多通道手势分解系统"） | 追问 "so what" → 从系统到 contribution |
| **延伸 paper**（"这篇 paper 做了 X，我想推进"） | 边界追问 → 你跟他的区别到底在哪 |
| **检验 draft**（"我的 contribution 写了三条"） | 攻击式提问 → 每条 contribution 能不能站住 |

---

## Phase 1: 苏格拉底澄清

> **目标**：把模糊的研究直觉或系统描述，逼成一个清晰的 research question。
> **输出**：一句话的 research question + 翻出来的假设。
> **规则**：这个阶段只问问题，不给答案，不给 framing 建议。

### 四类必问问题

**1. 澄清类** — 把模糊概念变具体

- "你说的 X 具体指什么？能举一个 concrete example 吗？"
- "你的系统/方法跟现有的 [最相关的 work] 有什么本质区别？"
- "你解决的问题，在 real-world 里长什么样？谁会遇到这个问题？"
- "你说'更好' — better 是什么意思？faster? more expressive? more accessible?"

**2. 假设探测** — 把研究假设翻出来

- "你在假设什么是 true？如果这个假设是错的，你的 contribution 还成立吗？"
- "你假设现有方法不够好 — 不够好的 evidence 是什么？"
- "你假设用户需要/想要这个能力 — 有没有 formative study 支撑？"
- "你假设这个方法能 generalize — generalize 到什么范围？"

**3. 视角翻转** — 从 reviewer 角度看

- "一个 skeptical reviewer 看到你的 title，第一反应会是什么？"
- "如果有人说 'just use a slider/button/menu'，你怎么回？"
- "最相关的 10 篇 related work 里，有没有人已经做过类似的？"
- "如果你的 contribution 被 reject 了，最可能的原因是什么？"

**4. 元问题** — 质疑问题本身

- "你在问 'how to build X' 还是 'why X matters'？哪个是真正的 research question？"
- "这是一个 system paper、technique paper、empirical paper、还是 design paper？"
- "这个问题的 answer 对 HCI community 有什么意义？who cares?"
- "如果这个问题已经被回答了，你会失望还是松一口气？"

### Phase 1 退出条件

> 当你能用一句话回答 **"这篇 paper 在回答什么 research question？"** 时，Phase 1 结束。

**Phase 1 交付物格式**：
```
## Research Question
[一句话，格式：「How does/can [method/system] enable [capability] for [users] in [context]?」
或 「What is the effect of [X] on [Y] in [Z context]?」]

## Paper 类型判定
[System / Technique / Empirical / Design — 以及为什么]

## 过程中翻出来的关键假设
- 假设 1: ...
- 假设 2: ...
- 假设 3: ...
```

---

## Phase 2: 第一性原理拆解

> **目标**：把 research question 拆到不可再分的理论/技术/领域事实层，构建 contribution。
> **输出**：三张清单 + 初步 contribution statement。
> **规则**：每一条都要过「已验证的知识 vs 未验证的假设」检验。

### 三张清单

**清单 A: 不可再分的理论基础**

问这些问题来提取：
- "这个工作建立在什么理论上？这个理论在 HCI 里被广泛接受吗？"
- "有没有 prior work 已经验证了你依赖的理论前提？"
- "你的 novelty 是在理论层、系统层、还是应用层？"
- "如果去掉理论框架，你的 contribution 是不是就变成了 engineering report？"

**每一条的检验**：
> "这是已发表的、peer-reviewed 的知识，还是我自己的 assumption？"

**清单 B: 不可再分的技术/实现事实**

问这些问题来提取：
- "系统的核心技术 pipeline 是什么？哪些部分是真正 novel 的？"
- "哪些部分是已有技术的组合？组合本身有 novelty 吗？"
- "性能/精度/延迟的 ground truth 数字是什么？"
- "什么技术限制是当前不可突破的？（硬件、算法、数据）"

**每一条的检验**：
> "这是可复现的实验数据，还是 preliminary observation？"

**清单 C: 不可再分的领域约束**

问这些问题来提取：
- "目标会议（CHI/UIST）的 review criteria 是什么？"
- "这个领域的 evaluation norm 是什么？（user study? technical evaluation? deployment?）"
- "有没有 ethical constraints？（IRB, 用户隐私, 特殊群体）"
- "Demo-driven paper 在目标会议的接受度如何？需要 user study 吗？"

**每一条的检验**：
> "这是会议明确要求的，还是我以为的？"

### HCI/CHI/UIST 领域内置知识（Baked-in）

拆解过程中，主动检查以下 HCI 研究常识：

| 检查项 | 核心问题 |
|--------|----------|
| **Contribution 类型** | Technical（新系统/算法）、Empirical（新发现/洞察）、Design（新交互范式）、Methodological（新研究方法）— 你是哪种？混合了几种？ |
| **Novelty 层级** | 全新概念 > 新组合/新应用 > 改进现有 > 复现+扩展 — 你在哪层？够不够？ |
| **"Why not just..."** | 为什么不用 slider/button/menu/touch/voice？你的方法比 baseline 好在哪？好多少？ |
| **Generalizability** | 你的方法只适用于 [specific object/gesture/context]，还是能 generalize？ |
| **Evaluation 强度** | No study (weakest) < Expert review < Demo scenarios < Controlled study < Longitudinal deployment (strongest) — 你在哪层？目标会议接受吗？ |
| **Formative vs Summative** | 你有 formative study 支撑设计决策吗？还是直接从直觉出发？ |
| **Prior art 距离** | 跟最相关的 1-2 篇 paper 的具体差异是什么？是 incremental 还是 fundamentally different？ |
| **Reproducibility** | 你的系统/方法别人能复现吗？需要特殊硬件？ |

### 基于三张清单，构建初步 Contribution Statement

格式：
```
## 三张清单

### A. 理论基础
1. [理论/框架] — 出处：[paper/textbook]
2. ...

### B. 技术事实
1. [事实] — 证据：[实验数据/实现细节]
2. ...

### C. 领域约束
1. [约束] — 来源：[会议 CFP/领域惯例]
2. ...

## 初步 Contribution Statement

基于三张清单，本文的 contribution 是：
1. [Contribution 1] — 新颖性论证：[为什么这在 prior work 里没有]
2. [Contribution 2] — 新颖性论证：[...]
3. [Contribution 3 (optional)] — 新颖性论证：[...]

## 被拆掉的假设
- 假设 1: [证实/证伪] — 因为 [...]
```

### Phase 2 退出条件

> 三张清单各至少 3 条，每条通过检验，且 contribution statement 的每一条都能追溯到清单条目。

---

## Phase 3: 奥卡姆剃刀 + Reviewer 防御

> **目标**：削减不必要的 claim 和 scope，然后模拟 reviewer 攻击，构建防御。
> **输出**：精简后的 contribution statement + reviewer defense sheet。
> **规则**：每个被保留的 claim 都必须有清单条目 + evidence 支撑。

### Part A: 奥卡姆削减

**Step 1: Contribution 假设计数**

对每条 contribution，数它需要多少假设才能成立：

| 因素 | 复杂度成本 |
|------|-----------|
| 每个未验证的 assumption | +1 |
| 需要用户同意的主观判断 | +2 |
| 需要特定硬件/环境才能复现 | +2 |
| Claim 依赖未完成的 user study | +3 |
| "完美风暴"条件（多件事同时成立） | +5 |

**Step 2: 削减测试**

对每条 contribution 问：
- "去掉这条，paper 的核心 story 还成立吗？" → 成立就降级为 secondary contribution
- "这条 contribution 有足够的 evidence 支撑吗？" → 没有就删或降级
- "这条是不是其实是另一条的 sub-contribution？" → 是就合并
- "Scope 能不能再缩小但 contribution 不变？" → 能就缩

**Step 3: 接受复杂度的条件**

以下情况保留：
- **理论清单 A 要求**：contribution 直接建立在已验证理论上
- **技术清单 B 支撑**：有可复现的实验数据
- **会议规范要求**：目标会议明确期望这类 contribution

### Part B: Reviewer 攻击模拟

**三级攻击模拟（全部执行）**：

#### Level 1: Checklist 自检（轻度）

逐项过 HCI reviewer 常见 concern：

```
Novelty:
- [ ] 跟 [最相关 paper] 的区别是否清晰且 substantial？
- [ ] 是否只是 incremental improvement？
- [ ] "为什么不直接用 [simpler approach]？" 有没有好答案？

Evaluation:
- [ ] Evaluation 方法是否匹配 contribution 类型？
- [ ] 如果没有 user study — 有没有替代的 evidence？
- [ ] Technical evaluation 的 metrics 是否合理？

Generalizability:
- [ ] 方法是否只在特定条件下有效？
- [ ] 能否 generalize 到其他 [objects/gestures/users/contexts]？
- [ ] 是否讨论了 limitations？

Writing & Framing:
- [ ] Title 和 abstract 是否准确反映了实际 contribution？
- [ ] Related work 是否全面？有没有漏掉关键 paper？
- [ ] Contribution statement 是否 over-claim？
```

#### Level 2: Persona 模拟（中度）

模拟 2 个 reviewer persona，各写一段 review：

**Reviewer A: "Skeptical Systems Researcher"**
> 关注：技术深度、实现细节、可复现性、性能数据
> 倾向质疑：系统贡献是否足够、是否只是工程工作

**Reviewer B: "Design-Oriented AC"**
> 关注：用户需求的 evidence、设计决策的依据、evaluation 的生态效度
> 倾向质疑：formative study 缺失、scenario 是否 cherry-picked

每个 persona 的 review 格式：
```
### Reviewer [A/B]: [Persona Name]

**Summary**: [一句话概括对 paper 的理解]

**Strengths**:
1. ...
2. ...

**Weaknesses** (ranked by severity):
1. [Major] ...
2. [Major/Minor] ...
3. [Minor] ...

**Questions for Authors**:
1. ...

**Overall Assessment**: [Accept / Weak Accept / Borderline / Weak Reject / Reject]
```

#### Level 3: Red Team（重度）

对每条 contribution，找**最强反驳**，然后要求 pre-rebuttal：

```
### Red Team Attack on Contribution [N]

**Contribution**: [原文]

**最强攻击**: [如果要 reject 这条 contribution，最有力的理由是什么？]

**攻击依据**: [引用哪篇 prior work / 哪个 alternative approach / 什么 evidence gap]

**Pre-rebuttal**: [你怎么回应这个攻击？需要什么额外 evidence？]

**Rebuttal 可信度**: [Strong / Moderate / Weak — 如果 Weak，这条 contribution 需要修改]
```

### Phase 3 交付物格式

```
## 精简后的 Contribution Statement

1. [Contribution 1] — 假设数：N，复杂度：X
   - 支撑清单条目：A1, B2, B3
   - 新颖性论证：[...]
2. [Contribution 2] — 假设数：N，复杂度：X
   - 支撑清单条目：A2, B1, C1
   - 新颖性论证：[...]
3. [Contribution 3 (if kept)] — ...

## 被砍掉 / 降级的 Claim
- [原 Contribution X] → 降级为 secondary / 删除
  - 原因：[假设太多 / evidence 不足 / 是其他 contribution 的子集]

## Reviewer Defense Sheet

### Level 1: Checklist 结果
[逐项标注 pass/fail/needs-work]

### Level 2: Persona Reviews
[Reviewer A + Reviewer B 的模拟 review]

### Level 3: Red Team
[每条 contribution 的攻击 + pre-rebuttal]

### 综合防御策略
- 最大风险点：[...]
- 需要补充的 evidence：[...]
- 建议的 rebuttal 策略：[...]
```

---

## Verification Checklist

```
Phase 1:
- [ ] 能一句话说清 research question
- [ ] 翻出了至少 3 个隐藏假设
- [ ] 确认了 paper 类型（system/technique/empirical/design）
- [ ] 问了至少一个元问题（质疑问题本身）

Phase 2:
- [ ] 三张清单各至少 3 条
- [ ] 每条通过了「已验证 vs 未验证」检验
- [ ] 检查了 baked-in HCI 常识表的每一项
- [ ] 每条 contribution 可追溯到具体清单条目
- [ ] Contribution 没有 over-claim（claim ≤ evidence）

Phase 3:
- [ ] 做了假设计数和削减测试
- [ ] 完成了 Level 1 checklist 自检
- [ ] 完成了 Level 2 双 persona 模拟 review
- [ ] 完成了 Level 3 red team（至少对 top 2 contributions）
- [ ] 每条保留的 contribution 有 pre-rebuttal
- [ ] 识别了最大风险点和需要补充的 evidence
```
