# m83两项Skill交叉审计（2026-12-27）

## 审计范围

两项Skill依据1980年原著书目、9章目录、Google Books可见预览及对原著pp.83–85的直接引述进行内部逻辑审查。原著完整连续正文未读取，故不作内容级全文验收。

## 一、独立功能

| Skill | 核心问题 | 输入 | 产出 | 边界 |
|---|---|---|---|---|
| philosophical-puzzlement-recognition | 儿童的问题是否存在超出事实缺口的哲学困惑 | 原始问题、情境、事实信息 | 哲学困惑假设与回应方式 | 识别入口，不负责完整对话过程 |
| collaborative-philosophical-inquiry | 成人如何与儿童共同澄清和处理哲学困惑 | 已识别困惑、儿童想法、成人知识 | 概念澄清、理由比较、暂时结论和开放问题 | 处理对话过程，不负责初始问题分类 |

两项输入和产出不同，保留为独立Skill。

## 二、旧七项交叉处理

1. invitation-detector并入philosophical-puzzlement-recognition；“请帖”仅作隐喻。
2. playmate-cultivation与probe-over-answer合并为collaborative-philosophical-inquiry；删除成人资格论、永不回答和九步闭环。
3. five-six-window撤销作者方法归属；目前无证据证明1980年原著提出固定五六岁窗口模型。
4. text-juxtaposition保留待核；若原著正文显示它是稳定、独立的作者实践，再单独建Skill。
5. underestimation-alert降为全库共享的评价偏差审查工具。
6. wonder-archive降为全库共享的儿童问题记录工具，不归为作者固定方法。

## 三、来源边界

- 1980年原著的完整目录为9章，旧Skill的2.2、4.2、6、7.1、9.1、Q1–Q5等并非正式目录结构。
- 1980年书中关于共同反思和放下防御的论述可见于pp.83–85；本轮通过学术评论对原著的直接引述核对。
- 1984年《Dialogues with Children》中的故事开端教学法不能倒灌为1980年本书方法。
- “五六岁窗口”“惊奇存续律”“渡口石档案”等均未核验为作者原话或作者模型。

## 四、结论

两项Skill具有独立功能，内部逻辑通过。其他五项按来源归属撤销、合并、降级或待核。

验收范围：internal_coherence_only。
source_coverage：bibliographic_and_partial_preview。
