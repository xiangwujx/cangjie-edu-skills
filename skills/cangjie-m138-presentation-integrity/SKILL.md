---
name: cangjie-m138-presentation-integrity
description: |
  当你制作课件、图文材料、multimedia 内容，想知道图文该怎么排、什么该删、图配声音还是配文字，想削减"呈现方式造成的浪费"时使用。语言信号：「图文怎么排」「要不要配动画」「同一内容说两遍」「字太多还是图太多」「课件花哨但学不会」。适用于课件制作、多媒体设计、图文排版、教材呈现；不适用于内容本身有错的场景或动机问题。英文触发：split-attention effect / redundancy effect / modality effect / multimedia presentation design.
source_book: 《认知负荷理论》 约翰·斯威勒（John Sweller）等
source_edition: "John Sweller, Paul Ayres, and Slava Kalyuga, *Cognitive Load Theory*, Springer, 2011, first edition, 274 pp., DOI 10.1007/978-1-4419-8126-4, ISBN 978-1-4419-8125-7 (hardcover), 978-1-4419-8126-4 (ebook). Full PDF text was obtained and key chapters/effects reviewed; not a page-by-page commentary. See `new-library/sources/m138-final-acceptance-2026-12-28.md`."
source_chapter: Chapter 9, The Split-Attention Effect, pp.111–128; Chapter 10, The Modality Effect, pp.129–140; Chapter 11, The Redundancy Effect, pp.141–154.
tags: [multimedia, split-attention, redundancy, modality, presentation]
related_skills: [cangjie-m138-three-ledgers-audit, cangjie-m138-element-interactivity, cangjie-m138-design-review-loop, cangjie-m138-worked-example-first]
---

# 呈现完整性：图文就近整合、删冗余、用双通道

## R — 原著依据与项目来源

> 「第9–11章分别讨论分散注意、模态和冗余效应；其效果取决于信息关系、呈现方式、任务复杂度和学习者条件。」【转述·推断】

— 据原著第9章分散注意效应、第10章模态效应、第11章冗余效应。

---

## I — 原著理论与项目级提炼

三个效应共同处理"外在负荷"这一本账——由呈现方式不当造成的浪费。分散注意效应（split-attention）：图文分离迫使读者做心理整合，增加负荷，故须物理就近整合（标注贴近被标注的图）。冗余效应（redundancy）：重复呈现同一信息（如图＋逐字解说）反而有害，删去重复解说优于保留。通道效应（modality）：在适当条件下，图像配口头讲解可减轻视觉通道负担；是否优于屏幕文字取决于材料复杂度、同步性、可回看需求和冗余风险。

机制是"识别浪费→整合/删冗/换通道→复核必要信息"：它对抗的是"图文并茂、动画、多渠道呈现一定更好"的常识——斯威勒要用实验区分"有益的多通道"与"有害的重复"（项目背景说明）。它把"课件好坏"从审美口味变成可诊断的技术问题（项目迁移）。

项目判断：相关效应研究中有不少受控实验，迁移到真实课堂须验证。冗余指同一信息的重复呈现，不等于重复练习；分散信息是否有助于比较，需依任务判断。可迁移到课件制作、图文排版、多媒体设计。

---

## A1 — 原著研究依据与项目迁移

### 案例 1：课件制作中的整合与删冗（项目构造示例）
- **问题**：课件如何优化呈现以降低外在负荷。
- **方法论的使用**：用M1＋M3检查"图文是否分离、是否有重复解说"，结论是整合与删冗最见效果。
- **结论**：呈现方式造成的浪费是课件审查的主要杠杆。
- **结果**：风险提示"删过头丢失必要信息"。

### 案例 2：与Mayer多媒体学习原则的比较（外部理论对照）
- **问题**：多媒体学习中"多通道"与"冗余"如何区分。
- **方法论的使用**：取用迈耶的多通道、双编码研究，强调"冗余有害"的边界。
- **结论**：模态效应与冗余效应需分别判断；不能推出“声音总优于文字”的普遍规则。
- **结果**：与多媒体学习研究互补而分歧，明确"有益多通道 vs 有害重复"的界线。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill？

1. 制作课件，想知道图文该怎么排、标注放哪。
2. 纠结"要不要加动画、配声音还是配文字"。
3. 同一内容用了图又用了大段文字，担心重复。
4. 课件花哨但学生学不会，想找呈现层面的原因。
5. 评审教材/文档的呈现质量。

### 语言信号（出现这些就应激活）

- 「图文怎么排 / 要不要配动画」
- 「同一内容说两遍 / 字太多还是图太多」
- 「课件花哨但学不会 / 标注放哪」
- 英文：split-attention effect / redundancy effect / modality effect / multimedia presentation design

### 与相邻 skill 的区分

- 与 `cangjie-m138-three-ledgers-audit` 的区别：三本账是整体诊断框架，本 skill 专管削减"外在负荷"的具体技术。
- 与 `cangjie-m138-element-interactivity` 的区别：元素交互性管"内在负荷"（内容难度），本 skill 管呈现方式（外在负荷）。

---

## E — 项目级执行流程（仓颉操作化，非作者原著步骤）

1. **锁定呈现单位**：选一页或一个图文片段。
   - 完成标准：对象边界明确。
2. **查分散注意**：图文是否分离、标注是否远离被标注对象。
   - 完成标准：列出分离点。
3. **就近整合**：把标注移到图旁、把相关文字与图物理贴近。
   - 完成标准：读者无需来回对照即可理解。
4. **查冗余**：找出同一信息的重复呈现（图＋逐字解说）。
   - 完成标准：列出重复点。
   - 判停条件：删前确认是"重复呈现"而非"必要重复练习"，避免删掉必要信息。
5. **选通道**：当图像复杂、口头信息可同步且无需反复回看时，可测试图配口头讲解；需要精确检索或复看时，文字可能更合适。
   - 完成标准：选择双通道呈现，避免视觉通道过载。
6. **复核**：确认删冗后必要信息完整、学生理解未受损。
   - 完成标准：产出"改动清单＋保留的必要信息"。

---

## B — 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- 内容本身有错（呈现优化救不了错误内容）。
- 动机、兴趣是主要瓶颈时。
- 整体性、创造性任务的呈现（难以套用元素化呈现原则）。

### 原著边界与项目风险

- 项目边界：不要把冗余信息与必要重复练习混为一谈。
- 把"冗余效应"读成"多通道有害"——混淆有害重复与有益双通道（项目边界提示）。

### 作者的盲点 / 时代局限

- 项目边界：分散信息在某些比较任务中可能有助于对照；是否整合需结合材料关系和学习目标判断。
- 效应多为实验室短时、人工材料，真实课堂长期效果证据不足（项目适用边界）。

### 容易混淆的邻近方法论

- 与迈耶多媒体学习原则不同：本 skill 取用其双通道与整合，但更强调"冗余有害"的边界，二者互补而分歧。

---

## 相关 skills

- composes-with: `cangjie-m138-three-ledgers-audit`（削减外在账的具体技术）
- contrasts-with: `cangjie-m138-element-interactivity`（一个管外在，一个管内在）
- part-of: `cangjie-m138-design-review-loop`（七步审查的第四步"选效应"）
- composes-with: `cangjie-m138-worked-example-first`（样例的标注也须就近整合）

## 审计信息

- **三重验证**：V1 ✓（第9–11章）；课件检查流程和Mayer理论对照属于项目应用，模态效应必须保留条件限制。
- **原著来源**：Sweller, Ayres, and Kalyuga, *Cognitive Load Theory* (2011), Chapters 9–11.
- **项目分析材料**：LY.md, used only for the presentation review workflow.
- **蒸馏时间**：2026-12-18


## 方法归属与版本边界

- 分散注意、模态和冗余是原著第9—11章分别讨论的效应。
- 本Skill把三种效应整合为课件审查流程，属于项目操作化；Mayer多媒体学习理论是外部比较来源，不应混作Sweller等人的原著方法。
- 模态效应不是“图配声音永远优于图配文字”的普遍规则。需结合材料复杂度、元素交互性、信息同步、可回看需求及冗余风险判断；必须用学习结果检验本地设计。
