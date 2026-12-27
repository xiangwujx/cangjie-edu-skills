# m139《我们怎样思维》原著核验与阶段验收

日期：2026-12-28

## 目标版本

John Dewey, *How We Think*. D. C. Heath & Co., 1910. Boston, New York, Chicago. Original English first edition.

本次采用1910年原版。人民教育出版社2005年姜文闵译本馆藏记录明确标注源文本为1910年英文版 *How We Think*。1933年修订版有独立副标题 *A Restatement of the Relation of Reflective Thinking to the Educative Process*，且对1910年文本进行了扩充和改写，不能混用。

## 原著可得性

- Wikisource完整转录核对标题页、版权声明、序言和目录。
- Project Gutenberg eBook #37423提供1910年版完整英文转录，含标题页、版权页、序言、16章目录和正文至索引。
- 1910年原版完整文本可访问，足以开展章节级方法蒸馏。
- Gutenberg转录说明仅作少量拼写和排印修正，且更正一处原版印刷错误。

## 版本边界审查

旧仓库的m139七项Skill存在版本混用风险：其中“attitude-skill-unity”明确锚定1933年修订版第一部分的三种态度；“suspended-judgment”等Skill也引用1933年态度论作为支撑。本次新库只以1910年原版为依据，不将1933年新增的虚心、专心致志、责任心三态度系统并入1910年蒸馏。后续旧Skill迁移时须单独标注版本或拆分归属。

## 原著结构

1. Part I — The Problem of Training Thought：Chapters I–V.
2. Part II — Logical Considerations：Chapters VI–XI.
3. Part III — The Training of Thought：Chapters XII–XVI.

## 核心理论结构

- 思维概念辨析：意识流动、想象、信念和反省思维。
- 思维训练的教育必要性与自然资源。
- 学校条件和心理起点—逻辑终点的关系。
- 完整思维行为：困惑、问题、暗示、推理、检验；阶段流动而非固定程序。
- 归纳与演绎相互依赖。
- 判断是对事实的解释，需要悬置和检验。
- 概念意义通过关系、经验和应用形成。
- 具体与抽象的转换。
- 经验思维向科学思维的提升。
- 活动、语言、观察、信息传递和课堂问答中的思维训练。
- 意识分析与隐含习惯、游戏与工作、个人经验与社会传递之间的平衡。

## Skill清单

共16项，对应原著16章：
1. reflective-thinking-definition
2. training-thought-purpose
3. natural-resources-for-thinking
4. school-conditions-for-thinking
5. psychological-logical-alignment
6. complete-act-of-thought
7. inference-control
8. judgment-and-fact-interpretation
9. meaning-and-concept-formation
10. concrete-abstract-transition
11. empirical-scientific-thinking
12. activity-based-thinking
13. language-as-sign-system
14. observation-and-information
15. recitation-as-inquiry
16. balanced-thinking-habits

## 内部质量验收

- 每项采用 R/I/A1/A2/E/B 六段结构。
- 每项包含 quality_checks 和 related_skills。
- 每项有明确章节锚点、输入、适用范围、执行步骤和边界。
- 16项按原著章节形成完整链条，避免将一个五阶段闭环重复拆成多个相似技能。
- 对五阶段非线性、归纳演绎互补、具体/抽象非物理对象二分、语言作为广义符号、他人信息作为证据等关键理论作出校正。

## 结项判断

**m139 1910年原版内容级蒸馏与内部逻辑验收完成。** 旧仓库七项Skill需要按版本边界重新整理，尤其不能把1933年修订版的态度论倒灌进1910年原版。
