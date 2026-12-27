# m90最终验收报告（2026-12-27）

## 一、目标作品

Émile Durkheim, *L'évolution pédagogique en France*。课程于1904–1905年讲授，1938年由F. Alcan分两卷出版，Maurice Halbwachs作导言。1938年版为Durkheim去世后的课程稿出版，不是生前定稿的单卷专著。

## 二、来源覆盖

已核对BnF 1938年两卷书目、Halbwachs导言、两卷完整目录，并读取UQAM提供的法语原文全文中的关键章节：
- 第一部分第1章：教师教育学文化与课程改革；
- 第二部分第V–VII章：耶稣会与大学制度比较、纪律系统；
- 第二部分第XII–XIII章：人的教学与自然教学。

source_coverage：partial_text。两卷全文可得，核心章节已核；本轮未逐页通读全部268页电子文本。

## 三、Skill验收结果

**5/5项新建Skill通过内部逻辑验收。**

| 序号 | Skill文件 | 核心功能 | 状态 |
|---:|---|---|---|
| 1 | historical-sociological-education-analysis.md | 教育制度的历史社会学分析 | accepted |
| 2 | comparative-education-institution-analysis.md | 教育制度比较分析 | accepted |
| 3 | pedagogical-culture-for-reform.md | 教师教育学文化与改革实施 | accepted |
| 4 | human-nature-curriculum-integration.md | 人与自然两类知识的课程整合 | accepted |
| 5 | jesuit-discipline-system-analysis.md | 耶稣会学院纪律系统分析 | accepted |

五项均采用R/I/A1/A2/E/B结构，补齐输入、适用条件、执行步骤、产出、停止条件和职责交接。操作步骤为本库提炼，不冒充Durkheim固定流程。

## 四、旧七项处理

- discipline-vs-whole：撤销“纪律—全人永恒两极”作者归属；并入制度比较边界。
- educate-for-person：重建为human-nature-curriculum-integration。
- five-step-genealogy：重建为historical-sociological-education-analysis；五步流程是解析者操作化。
- school-as-social-organ：明确主要来自Halbwachs导言；不归为Durkheim正文原句。
- social-origin-of-ideas：并入历史社会学教育分析，删除简单“思想是社会镜子”表述。
- socialization-lens：迁移至Durkheim其他教育学原著，尤其《Éducation et sociologie》。
- teleology-four-critiques：降为全库共享历史叙事审计工具。

## 五、关键纠正

1. 1938年版出版的是1904–1905年课程稿，Halbwachs导言不等于Durkheim原文。
2. 耶稣会与大学的教育目的和基本程序并非截然相反，差异主要在使用方式、强度、节奏和文化态度。
3. Durkheim对耶稣会纪律制度的分析包括持续个人化监督和竞争机制，同时指出高强度训练可能导致表面产出突出、深层成熟不足。
4. 结尾两章强调人的教学与自然教学互相补充和渗透，不支持“教育为人就应削弱科学”的解读。
5. “方法化社会化”定义与“学校是社会器官”需分别追溯其他作品/编辑导言，不能无标记归入本书。

## 六、GitHub文件

- Skill目录：new-library/skills/m90/
- 来源审计：sources/m90-durkheim-evolution-pedagogique-source-audit-2026-12-27.md
- 旧候选审计：sources/m90-legacy-candidate-audit-2026-12-27.md
- 交叉审计：sources/m90-core-skill-cross-audit-2026-12-27.md
- 当前状态：sources/m90-current-status-2026-12-27.md

## 最终结论

m90按已核原文范围完成内部逻辑验收，5项Skill accepted。已纠正Halbwachs导言与Durkheim正文的归属混淆，并撤销“纪律—全人两极”误读。

验收范围：internal_coherence_only。
source_coverage：partial_text（两卷全文可得，核心章节已核）。
