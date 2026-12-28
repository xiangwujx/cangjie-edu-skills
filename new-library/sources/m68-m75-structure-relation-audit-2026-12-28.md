# M68—M75结构与关联复核记录（2026-12-28）

## 一、范围与标准

范围：M68—M75，共8本书、56张Skill文件，每本7张。

依据：`new-library/FRAMEWORK.md`。逐文件检查：
- YAML frontmatter与稳定ID；
- R — Role、I — Instructions、A1 — Inputs、A2 — Applicability、E — Execution、B — Boundaries；
- `claim_status`来源主张分层；
- `quality_checks`使用者自检条件；
- 来源范围与章节锚点；
- 产出、停止条件和职责边界；
- 与同书其他Skill及跨书规范Skill的调用关系；
- 书目索引与实际文件对应关系。

## 二、结构检查结果

| 书目 | Skill数 | R/I/A1/A2/E/B | claim_status | quality_checks | 结果 |
|---|---:|---:|---:|---:|---|
| M68 Giroux | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M69 Illich | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M70 Spelke | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M71 佐藤学（2023） | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M72 佐藤学（2009） | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M73 佐藤学（2000） | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M74《教育技术学》 | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| M75 Lengrand | 7 | 7/7 | 7/7 | 7/7 | 通过 |
| **合计** | **56** | **56/56** | **56/56** | **56/56** | **通过** |

所有文件均补入`claim_status`，区分原著明示、文本概括和操作化扩展；并补入按各Skill决策功能定制的`quality_checks`。质量检查清单保留未勾选状态，供实际执行时逐项自检，不代表每次使用都已完成检查。

## 三、关联与职责检查

8本书各自的`skill-handoff-contracts`均列出7项Skill及其职责、输入输出或调用关系。交叉检查确认：
- M68：意识形态批判与课程知识政治审计分工明确；有教养的希望与m66行动闸门分工明确；三项规范复用Skill不另建重复流程。
- M69：概念逆转、隐性课程、制度谱系、制度垄断、学习网络和诊断—方案审计各有不同决策对象；“radical monopoly”与1971年“学校/制度垄断”概念边界保留。
- M70：建构块识别、领域特异性、标志性限制、跨物种证据、系统组合和证据承重审计分工明确；五步研究工作流只作协调器。
- M71：探究对话、共同挑战任务、渐进改革、愿景领导和组织关系地图分工明确；三原理与三层系统均标为本库分析框架。
- M72：课堂事件研究、同僚共研、技艺练习、倾听、居方和专业学习来源地图分工明确；花/种隐喻与世阿弥来源分层。
- M73：六项专项技能与一项协调器分层；现场互动、自我观察、关系观察、指标效度和同伴观察不互相替代。
- M74：介入前闸门、整体教学设计、环节级双主配置、项目范畴、实践检验和项目协调器分工明确。
- M75：挑战诊断、变革力量、评价尺度、制度整合、学习目标、多场域供给和阶段复盘分工明确。

### 跨书引用修正

发现M68 `ideological-critique`及其交接契约把`axiom-audit`错误指向m66。实际规范文件位于`new-library/skills/m64/axiom-audit.md`。已修正为调用m66 `language-audit`与m64 `axiom-audit`；目标文件存在，路径核对通过。

M72居方Skill与交接契约引用的m71 `exploratory-dialogue`路径存在。M68其余指向m66的规范复用文件均存在。

## 四、索引一致性

检查发现`new-library/SKILL-INDEX.md`原有M66后直接跳至M73，遗漏M67—M72六本书。已补入六个书目区段和42条Skill文件链接。自动核对结果：
- M67—M72：每本7个实际文件、7条索引链接；
- 42条链接均能解析到实际文件；
- M67—M72范围内无未编入索引的Skill文件；
- M67—M72范围内无指向不存在文件的索引链接。

随后对全库索引进行目录级扫描，发现M82、M89及M133—M145共15个书目标题缺失，已全部补入；同时删除M62、M64、M65三个过期“启动中”重复条目。最终自动核对：87个实际书目文件夹、87个唯一索引标题，缺失0、失效0、重复0。全库索引一致性检查通过。

M73—M75原有索引条目保留。

## 五、状态记录一致性修正

- M73 current-status与handoff-contract原有“7项draft、0项accepted”是旧阶段状态，已按最终验收记录修正为7项accepted、`internal_coherence_only`。
- M74 current-status与handoff-contract的draft状态已修正为7项accepted、`internal_coherence_only`。
- M75 handoff-contract中的draft状态已修正为7项accepted、`internal_coherence_only`。
- 各书原有`source_coverage`不因本次结构检查而提升。

## 六、原著覆盖边界（保持不变）

| 书目 | 当前来源覆盖 |
|---|---|
| M68 | partial_2011_publisher_contents |
| M69 | full_text_copy_read（第三方托管文本，初版扫描身份限制保留） |
| M70 | partial_2022_abstracts_plus_2000_2007_articles |
| M71 | partial_2023_japanese_contents |
| M72 | partial_2009_japanese_contents |
| M73 | bibliographic_and_partial_toc |
| M74 | bibliographic_and_partial_toc |
| M75 | bibliographic_and_partial_toc |

本次通过只针对结构、元数据、职责交接、引用路径和索引一致性。它不表示M68—M75八本书的原著正文全部可得或已完整核验，也不将内部逻辑验收提升为原著内容级验收。

## 七、结论

**M68—M75共56张Skill文件的结构与关联检查通过。**

已完成文件结构标准化、来源主张分层、自检条件补齐、交接关系复核、跨书路径修正、M67—M72索引补录、M82/M89及M133—M145索引补录、重复状态条目清理和状态记录校正。全库87个书目文件夹与87个唯一索引标题一致。原著覆盖限制全部保留。
