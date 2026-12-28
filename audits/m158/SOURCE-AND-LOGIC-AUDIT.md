# M158《Émile, ou De l'éducation》原著证据与七项Skill审计

审计日期：2026-12-28  
作者：Jean-Jacques Rousseau  
主要参照：1762年法文初版书目、2009年GF Flammarion/André Charrak现代法文参考版  
范围：七项M158 Skill

## 一、版本与书目核对

- **1762年初版**：BnF记录为La Haye，Jean Neaulme名义出版（BnF说明实际涉及巴黎出版者Nicolas-Bonaventure Duchesne），四册/四卷物理形态；作品内部结构为五卷（Livres I–V）。四册与五卷是不同层级，不构成矛盾。
- **2009年现代法文参考版**：GF Flammarion，André Charrak编注、导论及书目，841页，ISBN 9782081206922。
- **数字文本限制**：本轮可访问的MiMoText/roman18纯文本，TEI来源说明其印刷底本为1780—1789年Du Peyrou与Moultou《卢梭全集》第4、5卷，并非1762年初版OCR。该文本可用于后期法文文本核对，但不能称作1762年初版全文。
- **初版扫描**：BnF/Gallica有1762年初版扫描记录；本轮核对了BnF书目与数字化入口，但未完成四册逐页扫描核验。2009年Charrak版已核实书目与校勘信息，未取得可逐页复核的全本数字文本。

## 二、原著关键论点核对

1. **三种教育（Livre I）**：卢梭明确区分自然的教育、人的教育、事物的教育，并解释各自含义：自然教育是能力与器官的内在发展；人的教育是他人教会我们如何运用这些发展；事物教育是我们从对象与经验中获得的认识。三者应尽可能协调。
2. **自由与需要（Livre II）**：原文提出“真正自由的人只欲求自己能够做到的事，并做自己愿意做的事”。“自由 = 能力 ≥ 欲望”是Skill的现代公式化表达，不是卢梭原文数学公式。
3. **消极教育（Livre II）**：原文明确称第一教育应为“纯粹消极”，其含义是避免过早直接教授德性与真理，重点在保护儿童之心免于恶习、思想免于错误；不等于不教育或放弃成人指导。
4. **事物依赖与经验后果（Livre II）**：卢梭区分对事物的依赖与对人的依赖。破窗与种豆情节包含成人安排的教育情境；不能把所有情节简单概括为完全自然发生的后果，也不能把成人安排的限制包装成自然后果。
5. **发展阶段（Livre I–V）**：卢梭按年龄与能力发展安排教育内容。现代“敏感期”“窗口期”“阶段闸门”是分析者转译，不是卢梭的神经发展术语或现代实证阶段模型。
6. **作者生平与方案张力**：卢梭在《忏悔录》中承认五名子女被送入育婴院。该事实属于传记材料，不属于《爱弥儿》文本；可用于提出理论与实践责任问题，但不能单凭此事证明教育理论逻辑失效。
7. **社会与性别秩序（Livre V）**：Sophie部分包含明显的18世纪性别角色与女性教育规范。现代迁移必须明确其历史局限，不得将其自然化为当代性别教育原则。

## 三、MiMoText文本见证的使用边界

MiMoText/roman18 TEI文件的sourceDesc标明：
- digital source为Rousseau Online的 *Collection complète des œuvres de Jean-Jacques Rousseau*，2012年数字来源；
- print source为1780—1789年Du Peyrou与Moultou版；
- firstEdition字段仅记录1762年。

因此，MiMoText文本中可检索到三种教育、自由与欲望、消极教育、事物依赖、破窗与种豆等段落，但这些段落的核对状态应写为“后期法文文本见证”，不能写成“1762年初版逐页核验”。

## 四、七项Skill职责与边界

| Skill | 原著依据 | Skill建构内容 | 主要边界 |
|---|---|---|---|
| capacity-desire-ratio | Livre II自由与可实现欲望 | 能力—欲望不等式、年度回顾表、个人/组织迁移 | 不等式不是原著公式或科学测量模型；欲望并非一概有害 |
| consequence-feedback-loop | Livre II事物依赖、破窗与种豆 | 五步反馈流程、时间邻近/因果清晰检查、组织复盘 | 成人安排的后果不是纯自然后果；安全和权利风险必须先干预 |
| negative-education | Livre II消极教育 | 否定清单、阶段闸门、跨领域减法迁移 | 不等于不教育、放任或unschooling |
| pollution-source-diagnosis | Livre I自然与社会批判；Livre II—IV依赖与社会关系 | 内生/外生初步归因模型 | 不构成封闭二分；自然发展、环境、制度与个体差异可能交互 |
| premise-audit | 《爱弥儿》理想导师/教育实验；《忏悔录》传记材料 | 前提可满足性、导师悖论、误用通道 | 传记张力不能单独反证理论；作者生平与作品文本必须分源 |
| three-educations-audit | Livre I三种教育定义与协调命题 | 三渠道一致性审计表及组织迁移 | 自然教育不是社会评价或同伴奖励；不得强行把所有因素塞入三栏 |
| window-timing | Livre I—V发展阶段与教育安排 | 窗口期比喻、阶段闸门 | 不是现代敏感期/神经发展模型；不得设置普遍、不可逆的硬年龄阈值 |

## 五、本轮发现与修订

1. MiMoText文本来源被明确为1780—1789年全集版后期文本，不再与1762年初版混同。
2. 将“自然后果”统一收束为“事物依赖与经验后果”，并在破窗/种豆案例中明确成人安排情境的成分。
3. 修正“三种教育”案例中把“同伴奖励/社会影响”误标为“自然教育”的分类错误。自然教育指能力与器官的内在发展；人的教育包括成人教导和社会示范；事物教育指对象与经验。
4. 删除“unschooling”作为消极教育的英文触发词，避免把卢梭的消极教育误等同于现代非学校教育。
5. 明确“窗口期/敏感期/阶段闸门”是现代转译，不能把卢梭分期写成现代神经科学结论。

## 六、当前验收状态

- 书目与结构：通过。
- 法文关键论点：后期法文文本见证已作针对性核对；1762年初版四册未逐页核验。
- 2009年Charrak版：书目、编注与页数确认；未逐页核对全本。
- 七项Skill：结构与职责边界已修订，待最终元数据和关联抽查。
- V2真实教育实践、跨年龄学习者发展记录：未完成。
- V3历史语境、性别秩序、阶层条件及现代发展研究反例：未完成。

**结论：**可继续完成内部逻辑、触发路由和概念边界验收；原著证据状态必须保留为“部分核对”，不得标记为1762年初版全文通过。

## 七、来源链接与版本依据

- BnF, [1762年初版书目记录](https://catalogue.bnf.fr/ark:/12148/cb47519899s)：确认四册物理形态、La Haye/Jean Neaulme名义出版及实际巴黎出版者信息。
- BnF, [原版藏书与Gallica数字化入口](https://www.bnf.fr/fr/mediatheque/jean-jacques-rousseau-emile-ou-de-leducation)：确认原版馆藏为1762年四册。
- BnF, [2009年GF Flammarion/André Charrak版记录](https://catalogue.bnf.fr/ark:/12148/cb42086216s)：确认841页、ISBN 9782081206922及编注者。
- MiMoText, [TEI文本及来源说明](https://raw.githubusercontent.com/MiMoText/roman18/master/XML-TEI/files/Rousseau_Emile.xml)：sourceDesc明确记录数字文本所依据的印刷底本为1780—1789年Du Peyrou与Moultou《全集》；不可误标为1762年初版。
- MiMoText, [法文纯文本](https://raw.githubusercontent.com/MiMoText/roman18/master/plain/files/Rousseau_Emile.txt)：用于后期法文文本见证中的关键论点检索。
- Rousseau, [《忏悔录》五名子女相关段落（英译本）](https://web.ung.edu/media/university-press/WLA-Part%205.pdf)：仅用于传记事实核对，不作为《爱弥儿》文本内容。
- Stanford Encyclopedia of Philosophy, [Rousseau](https://plato.stanford.edu/entries/rousseau/)：辅助核对传记背景与思想史语境。
