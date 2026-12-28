---
name: cangjie-m70-evidence-weight-audit
description: |
  当你看到用一个间接指标（注视时长、行为表现、神经信号）直接推出一个强理论结论（"婴儿会算术""有数感"），想审计这个推断是否超载、竞争解释是否被排除时使用。语言信号：「这个结论是不是推过头了」「测的是能力还是表现」「有没有别的解释」「相关不等于因果」。适用于研究评审、数据结论审查、实验设计、AI评测指标反思；不适用于指标与结论同层直接对应的简单测量。英文触发：evidence weight / indirect measure / overinterpretation / performance vs competence / replication.
source_book: 《核心知识：人类先天的认知结构》 伊丽莎白·斯林·斯佩尔克
source_edition: Elizabeth S. Spelke, *What Babies Know: Core Knowledge and Composition, Volume 1*, Oxford University Press, online publication 2022-08-18, print publication 2022-11-10, print ISBN 978-0-19-061824-7, online ISBN 978-0-19-061825-4, DOI 10.1093/oso/9780190618247.001.0001, 532 pages. Source coverage limit: official book record, full table of contents and selected chapter abstracts were checked; continuous 2022 book text was not read. Supplementary sources Spelke (2000) and Spelke & Kinzler (2007) were checked at bibliographic, abstract and selected-passage level, not as complete page-by-page full-text audits.
source_chapter: 来源锚点：Spelke 2022官方摘要、章节摘要和目录；补充参照Spelke (2000)与Spelke & Kinzler (2007)的摘要及已核验原文段落。原字段中的5.3、7.2、7.5、6.3均为解析文件内部锚点；未读取2022年全书正文，不能将摘要信息升级为实验细节或原文方法。
tags: [evidence-weight, indirect-measure, replication, overinterpretation, audit]
related_skills: [cangjie-m70-signature-limits-diagnosis, cangjie-m70-domain-specificity-check, cangjie-m70-building-blocks-lens]
---

# 证据承重审计：间接指标能不能扛起这个结论

## R — 原文 (Reading)

> 「注视时间范式可作为'能力之窗'的默认假设。」【转述·推断】

— 据解析文本「6.3 原文金句第6条·【转述·推断】本文方法论默认前提」与「5.3 论证结构审计·最脆弱一环」【转述·推断】，锚点：7.2前提审计其一、5.3数量域算术解释、7.5误读三、7.3 Simon et al. 1995

---

## I — 方法论骨架 (Interpretation)

"证据承重审计"针对的是全文最脆弱一环：从注视时间到"婴儿在做加减"的推断链过长，刺激控制不封闭，竞争解释从未被排除。核心洞见："间接测量承担了超出其承载力的理论重量。"

审计对象是"默认前提"：①注视时间是能力的窗口（绩效与能力不分，是全部婴儿推断的阿喀琉斯之踵）；②跨物种行为同构蕴含机制同源（同形未必同质）；③任务特异性失败足以证明系统分仓；④四域分类穷尽初始状态；⑤组合无需解释（7.2）。它对抗的是"指标即结论"的跳跃——把绩效指标直接读成能力、把预期违背直接读成算术。

作者给出教科书级反例：Simon、Hespos与Rochat 1995对Wynn 1992算术实验加入轨迹与身份控制后，"算术"效应消失，证明原效应可由知觉因素驱动；Carey & Xu 2001提出对象档案的节俭解释；Leibovich 2017质疑数量系统的数特异性。

这一技术可迁移到研究评审、数据结论审查、AI评测指标反思，凡"用代理指标推强结论"处皆可用：拆链条、查控制、找竞争解释。

---

## A1 — 书中的应用 (Past Application)

### 案例 1：数量域算术解释的崩塌（5.3 最脆弱一环 / 7.3）
- **问题**：Wynn 1992"婴儿会加减"是否成立？
- **方法论的使用**：审计推断链——注视时间→预期违背→"婴儿做加减"，三步跳跃；Simon、Hespos & Rochat 1995加入轨迹与身份控制后效应消失，说明可由知觉因素驱动；Carey & Xu 2001以对象档案（上限3）节俭解释抽掉地基。
- **结论**：间接测量超载，算术解释是过度推论。
- **结果**：成为全文最脆弱一环——"婴儿算术证明婴儿会算术"被列为误读三（7.5）。

### 案例 2：几何域为何是"最硬一环"（5.3 最强部分）
- **问题**：为什么几何域的证据能承重，数量域不能？
- **方法论的使用**：对照——再定向任务设计干净（矩形房间凭几何、无视墙色）、刺激控制封闭、汇聚四类被试与跨文化研究，竞争解释被逐步排除。
- **结论**：证据承重取决于控制是否封闭、竞争解释是否被排除。
- **结果**：几何域与数量域形成承重能力的鲜明对照，是审计的正面样板。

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

- **三重验证**：V1 ✓（5.3最脆弱/最强一环、7.2前提审计、7.3 Simon et al./Carey & Xu/Leibovich、7.5误读三、6.3金句6多处佐证）／V2 ✓（可外推到研究评审、数据结论审查、AI评测指标反思等书中未明说场景）／V3 ✓（"间接测量承担超出承载力的理论重量""绩效≠能力"为反直觉判断）
- **来源文件**：伊丽莎白·斯林·斯佩尔克《核心知识》Y.md
- **蒸馏时间**：2026-12-18
