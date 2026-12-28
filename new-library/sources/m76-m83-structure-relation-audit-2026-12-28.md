# M76—M83结构与关联复核记录（2026-12-28）

## 一、范围与完成标准

范围：M76—M83，共8本书、52项新库Skill。

完成标准：
- 每项文件具备R/I/A1/A2/E/B六个正文区段；
- frontmatter保留书目、章节锚点、状态、来源覆盖和claim_status；
- 每项具备quality_checks、来源边界和职责交接说明；
- 逐书交接契约或交叉审计与实际Skill文件数量、名称和职责一致；
- 不因结构/关联检查提升原著正文覆盖等级。

## 二、文件数量核对

| 书目 | Skill文件数 | 关系审查依据 | 结构检查 |
|---|---:|---|---|
| M76 Freire | 7 | skill-handoff-contracts | 7/7通过 |
| M77 Illeris | 7 | skill-handoff-contracts | 7/7通过 |
| M78 Noddings, Starting at Home | 8 | skill-handoff-contracts + core-skill-cross-audit | 8/8通过 |
| M79 Noddings, The Challenge to Care in Schools | 4 | skill-handoff-contracts + core-skill-cross-audit | 4/4通过 |
| M80 Vygotsky, Thinking and Speech | 7 | core-skill-cross-audit | 7/7通过 |
| M81 Vygotsky, Pedagogical Psychology | 11 | skill-handoff-contracts | 11/11通过 |
| M82 Vygotsky, Mind in Society | 6 | skill-handoff-contracts + core-skill-cross-audit | 6/6通过 |
| M83 Matthews, Philosophy and the Young Child | 2 | core-skill-cross-audit | 2/2通过 |
| **合计** | **52** | **8/8书目均有关系审查材料** | **52/52通过** |

## 三、结构与元数据结果

52/52文件均检查以下项目：
- R — Role
- I — Instructions
- A1 — Inputs
- A2 — Applicability
- E — Execution
- B — Boundaries
- claim_status
- quality_checks
- 来源边界
- 职责交接或跨Skill关系说明

### 本轮修复的元数据缺口

**M76（7项）**
- 原frontmatter缺少source_book及source_chapters。
- 已补入目标作品Paulo Freire, *Pedagogia do Oprimido*（1968葡萄牙语原稿）及与四章结构相对应的主题锚点。
- 每个章节锚点均明确标注为目录层级映射、正文未读；协调器明确标记为全书整合，不归为作者固定九步法。

**M77（7项）**
- 原frontmatter缺少source_book及source_chapters。
- 已补入丹麦语原著《Læring》（2006修订版）书目，并对英语2007/2017版的辅助文本锚点作版本限定。
- Kolb经验学习模型明确归于David Kolb；Polanyi默会知识明确标记为外部理论来源；全书协调器明确标记为本库综合模型。

**M78（8项）**
- 原frontmatter已有source_book，但缺少source_chapters。
- 已依据已核目录补入章节索引；两项仅由出版社简介支持的候选，明确写明章节主题锚点及正文未读限制。
- source_coverage保持原有目录/简介级，不提升为章节正文覆盖。

M79—M83原有source_book与source_chapters字段已具备，本轮抽查均与README及来源审计所列版本范围相符。

## 四、职责与关联审查

- **M76**：银行式教育关系、批判意识、对话条件、压迫权力结构、实践反思、主题调查及综合协调器各有独立决策对象；协调器不复制专项步骤。
- **M77**：学习类型、三维条件、经验学习循环、具身/默会能力、障碍审查、结果证据和综合协调器分工明确；Kolb、Polanyi的理论归属未混同。
- **M78**：关怀关系、需要定义权、制度条件、论证起点、处所、关系性自我及两项摘要级候选各有不同输入与产出；概念反驳工具已移出本书专属方法序列。
- **M79**：学校连续性、关怀课程、学校实施和项目评价分开；与M78共享关怀伦理基础，但不复制其一般关系判断。
- **M80**：单位分析、概念实验、概念诊断、自我中心言语功能、词义发展、思维—词语过程及情感—智力动态分工明确；第6章相关候选继续待核。
- **M81**：行为反应、环境组织、情绪、注意、记忆、劳动、年龄适应、练习疲劳、审美、个别目标和儿童研究方法各有独立问题；全库共享工具不计入作者方法。
- **M82**：内化、符号自我调节、双重刺激实验、ZPD、游戏发展和书写前史分工明确；各项追溯到不同原始文本，1978年编辑集本的文本学限制保留。
- **M83**：哲学困惑识别与共同探究分别处理入口判断和对话过程；旧候选按来源归属合并、撤销或降为共享工具。

本轮未发现需要合并或删除的重复Skill。以上结论仅针对本组文件及已读取的交接/交叉审计材料。

## 五、原著覆盖边界

| 书目 | 原著覆盖状态（保持不变） |
|---|---|
| M76 | bibliographic_and_partial_toc |
| M77 | bibliographic_and_partial_text |
| M78 | bibliographic_and_partial_toc / publisher-summary-supported candidates |
| M79 | bibliographic_and_partial_text |
| M80 | partial_chapters_text |
| M81 | bibliographic_and_partial_text |
| M82 | bibliographic_and_partial_text |
| M83 | bibliographic_and_partial_preview |

结构和关联通过不代表原著正文全部可得、逐页核验完成，也不代表真实课堂或学习者实测通过。

## 六、结论

**M76—M83共52项Skill的结构与关联检查通过。**

本轮修复M76、M77共14项的书目与章节元数据，以及M78共8项的章节索引。原著来源范围、版本差异和未读取正文的限制均保留。
