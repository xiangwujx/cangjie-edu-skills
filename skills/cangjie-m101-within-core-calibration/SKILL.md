---
name: cangjie-m101-within-core-calibration
description: |
  当学习者在同一物理事件类别中观察到不同结果，却尚未识别决定结果的关键条件，或教学只提供反馈而未促成解释时，使用解释性变量学习机制。核心步骤是对比结果、识别条件、依据已有知识形成解释；不使用固定三级训练梯度。
source_book: 《核心认知及其超越：物理知识与数量知识的获得》 勒内·巴亚尔容、苏珊·凯里
source_edition: Renée Baillargeon and Susan Carey (2012), “Core Cognition and Beyond: The Acquisition of Physical and Numerical Knowledge,” Chapter 3 in Sabina M. Pauen (Ed.), Early Childhood Development and Later Outcome, Cambridge University Press, pp.33–65, ISBN 978-0-521-76550-3. Part I by Baillargeon; Part II by Carey. Full English chapter checked.
source_chapter: Part I Baillargeon, especially pp.45–48, Explanation-Based Learning (EBL). 原著机制为对比结果、条件识别、基于既有知识的解释；教学步骤属于本库操作化。
tags: [within-core-learning, explanation-based-learning, variable-identification, physical-reasoning]
related_skills: [cangjie-m101-core-system-lens, cangjie-m101-bootstrapping-bridge, cangjie-m101-domain-split-design, cangjie-m101-logic-triad-audit]
---

# 核心系统内解释性变量学习：从对比结果到因果解释

## R — 原著依据

Baillargeon将婴儿识别物理事件变量的过程解释为Explanation-Based Learning（EBL），主要包含三个环节：

1. 注意到相似物理表征导致了对比性结果（contrastive outcomes）。
2. 找出分别对应不同结果的条件。
3. 根据已有知识为“条件—结果”规律形成解释。

只有能够获得解释的条件—结果规律，才会被识别为新变量。解释可以较为初步，但必须把新变量整合进已有因果知识，避免把偶然差异或虚假变量当作知识。

## I — 方法论骨架

变量学习依赖“相似事件、不同结果”的可比较结构。学习者先发现现有知识无法预测的结果差异，再识别造成差异的条件，最后用已有知识解释这种规律。

例如，在遮盖事件中，学习者比较不同高度的盖子与物体是否露出，识别盖子高度与遮挡结果之间的条件关系，并利用已有的物体持续性及高度知识解释该规律。

本Skill聚焦物理事件类别内的变量学习。将这一机制转化为课堂教学设计，是本库的应用操作化，不等于原著提供了通用教学脚本。

## A1 — 原著内应用

### 遮盖事件中的高度变量
- **问题**：哪些条件决定物体被遮盖后的可见结果？
- **观察**：不同盖子高度导致物体部分露出或完全隐藏等对比结果。
- **条件识别**：学习者注意到盖子高度与遮挡结果之间的对应关系。
- **解释**：利用已有物体持续性及高度知识解释条件—结果规律。
- **结论**：高度作为新变量被纳入遮盖事件的表征系统。

## A2 — 触发场景

- 学习者观察到同类物理事件结果不同，却不能指出关键条件。
- 教学只给出“对/错”反馈，没有帮助学习者解释条件—结果关系。
- 学习者把偶然相关性当成稳定变量。
- 需要设计同一事件类别中的对比任务，帮助学习者发现变量。

不要仅因用户提到“练习”“反馈”“精细化”就触发；须存在变量识别与解释任务。

## E — 可执行步骤（本库操作化）

1. **限定事件类别**：选择同一物理事件类别中的相似情境，避免把不同类别的现象混作直接对照。
2. **构造对比结果**：保持关键背景尽可能相近，只改变候选条件，并记录结果差异。
3. **识别条件**：引导学习者指出哪些条件分别对应不同结果，排除无关差异。
4. **生成解释**：要求学习者调用已有知识解释条件为何导致结果差异；仅说出相关性不算完成。
5. **检验解释**：使用同一事件类别的新材料或新实例检验解释能否预测结果。
6. **标注迁移边界**：跨事件类别迁移须另行检验，不因一个类别内学会变量就推定普遍迁移。

完成标准：学习者能够说明对比结果、关键条件和基于已有知识的解释，并能在同类新情境中调用该变量。

## B — 边界

- EBL不能简化为“先对比、再总结规律”；解释是关键约束。
- 观察到统计关联不等于已经识别有解释支持的变量。
- 不将变量知识无条件迁移到不同事件类别。
- 婴儿研究机制不直接等同于所有年龄、学科的课堂教学程序。
- 原著没有提出固定“三级以上”训练梯度；不得把三级、固定次数或固定强度作为EBL的必要条件。
- 若学习者无法提供任何可检验的解释，应记录为变量识别尚未完成，不用增加练习层级掩盖机制缺口。

## 相关 Skills

- composes-with: `cangjie-m101-core-system-lens`（先分析物理核心系统）
- contrasts-with: `cangjie-m101-bootstrapping-bridge`（系统内变量丰富化与新表征建构）
- part-of: `cangjie-m101-domain-split-design`（作为系统内丰富化案例）
- audited-by: `cangjie-m101-logic-triad-audit`（检查发展解释是否交代起点、差异与机制）

## 审计信息

- 原著机制：EBL三环节，对比结果、条件识别、基于已有知识的解释。
- 本库操作化：六步教学设计检查程序。
- 已删除旧版“3级以上梯度训练”固定要求；不把训练层级当作EBL机制。
- 来源锚点：Baillargeon (2012), Part I, pp.45–48。
