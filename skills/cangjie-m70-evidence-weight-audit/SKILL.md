---
name: cangjie-m70-evidence-weight-audit
description: |
  当你看到用一个间接指标（注视时长、行为表现、神经信号）直接推出一个强理论结论（"婴儿会算术""有数感"），想审计这个推断是否超载、竞争解释是否被排除时使用。语言信号：「这个结论是不是推过头了」「测的是能力还是表现」「有没有别的解释」「相关不等于因果」。适用于研究评审、数据结论审查、实验设计、AI评测指标反思；不适用于指标与结论同层直接对应的简单测量。英文触发：evidence weight / indirect measure / overinterpretation / performance vs competence / replication.
source_book: 论文：Elizabeth S. Spelke, “Core Knowledge,” *American Psychologist*, 55(11), 1233–1243 (November 2000), DOI 10.1037/0003-066X.55.11.1233. This is an award address; the editor’s note states it was not peer reviewed. Supplementary: Spelke & Kinzler, “Core Knowledge,” *Developmental Science*, 10(1), 89–96 (2007), DOI 10.1111/j.1467-7687.2007.00569.x. External critiques: Carey & Xu (2001), “Infants’ Knowledge of Objects: Beyond Object Files and Object Tracking”; Leibovich, Katzin, Harel & Henik (2017), “From ‘Sense of Number’ to ‘Sense of Magnitude’.”
source_chapter: 2000 article editor’s note and sections “Core Knowledge of Objects,” “Core Knowledge of Numerosity,” “Learning of Number Words and the Counting Routine,” and “Conclusion.” External evidence critiques are identified separately.
tags: [evidence-weight, indirect-measure, replication, overinterpretation, audit]
related_skills: [cangjie-m70-signature-limits-diagnosis, cangjie-m70-domain-specificity-check, cangjie-m70-building-blocks-lens]
---

# 证据承重审计：间接指标能不能扛起这个结论

## R — 原文 (Reading)

> 「注视时间范式可作为'能力之窗'的默认假设。」【转述·推断】

— 据Spelke（2000）正文的任务控制和多方法证据；注意编辑说明指出该文为获奖演讲稿，未经同行评审。

---

## I — 方法论骨架 (Interpretation)

“证据承重审计”提醒研究者：注视时间是间接指标，不能单独等同于算术能力。Spelke（2000）并非只依赖注视时间；她还讨论了物体身份变化、位置变化、连续量控制，以及手动搜索和爬行选择等不同反应任务。结论强度应与控制和多方法证据相匹配。

审计对象是"默认前提"：①注视时间是能力的窗口（绩效与能力不分，是全部婴儿推断的阿喀琉斯之踵）；②跨物种行为同构蕴含机制同源（同形未必同质）；③任务特异性失败足以证明系统分仓；④四域分类穷尽初始状态；⑤组合无需解释（7.2）。它对抗的是"指标即结论"的跳跃——把绩效指标直接读成能力、把预期违背直接读成算术。

原稿对Simon、Hespos与Rochat（1995）的解释颠倒了结果：该研究复制Wynn（1992），发现婴儿在物体身份变化时仍对数量结果作出反应，Spelke（2000）将其作为支持数量表征的证据。Koechlin、Dehaene与Mehler（1998）进一步控制物体位置。Carey与Xu（2001）讨论婴儿物体表征与成人object files的关系，不是对婴儿算术的直接反驳。真正对数量特异性提出挑战的外部研究之一是Leibovich、Katzin、Harel与Henik（2017），他们强调连续量与数量判断难以完全分离。

这一技术可迁移到研究评审、数据结论审查、AI评测指标反思，凡"用代理指标推强结论"处皆可用：拆链条、查控制、找竞争解释。

---

## A1 — 书中的应用 (Past Application)

### 案例 1：Wynn（1992）与Simon等（1995）的证据链
- **问题**：Wynn 1992"婴儿会加减"是否成立？
- **方法论的使用**：审计推断链——注视时间→预期违背→"婴儿做加减"，三步跳跃；Simon等（1995）控制物体特征变化后仍观察到数量效应；Spelke（2000）还引用位置控制与不同反应任务的证据。Carey与Xu（2001）讨论物体表征与object files的关系，不能用作“算术效应消失”的证据。
- **结论**：间接测量超载，应区分婴儿对少量物体的精确追踪/加减预期，与后来的符号自然数和算术概念；不能把两者等同。
- **结果**：注视指标仍需结合任务控制与其他反应方式；该论文并未证明婴儿已掌握成人式符号算术。

### 案例 2：多方法与连续量控制如何提高证据承重
- **问题**：为什么几何域的证据能承重，数量域不能？
- **方法论的使用**：Spelke（2000）讨论物体追踪的注视、手动搜索和爬行选择任务，并在近似数量实验中控制密度、亮度、表面积和元素大小等连续变量。
- **结论**：证据承重取决于控制是否封闭、竞争解释是否被排除。
- **结果**：不同方法和刺激控制可提高证据强度，但仍需区分近似数量辨别、精确对象追踪与符号算术。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill？

1. 看到"指标X证明能力Y"的结论，想判断推断链是否过长。
2. 评审一份研究报告，想检查刺激/变量控制是否封闭。
3. 审查数据结论：想找未被排除的竞争解释。
4. 反思AI/产品评测指标：准确率是否等于真实能力。
5. 复盘一个被后续复刻推翻的"经典发现"。

### 语言信号（出现这些就应激活）

- 「这个结论是不是推过头了 / 一步到位的推断」
- 「测的是能力还是表现 / 代理指标」
- 「有没有别的解释 / 能不能复现」
- 英文：evidence weight / indirect measure / overinterpretation / performance vs competence / replication

### 与相邻 skill 的区分

- 与 `cangjie-m70-signature-limits-diagnosis` 的区别：限制诊断用失败模式推系统存在，本 skill 审查这种"推"是否超载（绩效≠能力）。
- 与 `cangjie-m70-domain-specificity-check` 的区别：特异性检验管"解释能否跨域搬运"，本 skill 管"间接证据能否支撑任何强结论"。

---

## E — 可执行步骤 (Execution)

1. **拆推断链**：把"指标→中间量→结论"逐步写出，标出每一步跳跃。
   - 完成标准：链条至少被拆成 2 步以上。
2. **查指标性质**：判断指标测的是绩效还是能力、是代理还是本体。
   - 完成标准：明确标注"绩效/能力"与"是否默认前提"。
   - 判停条件：若指标与结论同层直接对应，则承重无问题，停止深挖。
3. **查控制是否封闭**：检查是否加入关键控制条件（如轨迹、身份控制）。
   - 完成标准：列出已做控制与缺失控制各一项。
4. **找竞争解释**：至少提出一个能解释同一数据的替代理论（节俭解释）。
   - 完成标准：产出"主解释／竞争解释／是否排除"三栏。
5. **定承重结论**：给出"证据能支撑到哪一步"的判断，超出部分标【转述·推断】。
   - 完成标准：结论明确"可支撑"与"不可支撑"的边界，并提示复刻需求。

---

## B — 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- 指标与结论同层直接对应、无推断跳跃的简单测量。
- 时间紧迫只需接受现成结论的场合。
- 把"可能存在竞争解释"当成"结论必然错误"的怀疑一切。

### 作者在书中警告的失败模式

- 注视时间=能力窗口的默认前提，是全部婴儿推断的阿喀琉斯之踵（7.2其一）。
- 从预期违背到算术之间隔着未被封闭的解释竞争，是全文最脆弱一环（7.5误读三）。
- 同形未必同质——跨物种行为同构不蕴含机制同源（7.2其二、3.1）。

### 作者的盲点 / 时代局限

- 发展心理学可重复性危机对注视范式的全面检验，是成文时未见之物（7.1时代边界）。
- 本文自身对数量域的审计仍在进行，Leibovich 2017后争议未决（5.3、7.3）。

### 容易混淆的邻近方法论

- 与"统计显著性审查"不同：显著不等于承重，本 skill 审查的是"指标→理论结论"的语义跨度，而非数值显著。

---

## 相关 skills

- audited-by: `cangjie-m70-signature-limits-diagnosis`（审计"失败→系统"推断的承载力）
- contrasts-with: `cangjie-m70-domain-specificity-check`（特异性看跨域搬运，本 skill 看证据→结论跳跃）
- audited-by: `cangjie-m70-building-blocks-lens`（审计"建构块地基"证据是否承受理论重量）

## 审计信息

- **三重验证**：V1：2000年英文全文及编辑说明已核对；纠正Simon等（1995）结果归属；该文未经同行评审，Y.md及中文逐页映射待补／V2 ✓（可外推到研究评审、数据结论审查、AI评测指标反思等书中未明说场景）／V3 ✓（"间接测量承担超出承载力的理论重量""绩效≠能力"为反直觉判断）
- **来源文件**：伊丽莎白·斯林·斯佩尔克《核心知识》Y.md
- **蒸馏时间**：2026-12-18
