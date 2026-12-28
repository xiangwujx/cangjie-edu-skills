# M84—M91结构与关联复核记录（2026-12-28）

## 一、范围与标准

范围：M84—M91，共8本书、45项新库Skill。

逐文件检查：
- YAML frontmatter中的name、source_book、source_chapter/source_chapters、status、acceptance_scope、source_coverage、claim_status；
- R/I/A1/A2/E/B六个正文区段；
- quality_checks；
- 输入、产出、停止条件、来源边界和职责交接；
- 每本书的core-skill-cross-audit与实际Skill文件清单是否一致。

通过标准只针对结构、元数据、职责和关联，不代表原著全文均已读取。

## 二、文件数量与结构结果

| 书目 | Skill数 | 关系审查文件 | 结构结果 |
|---|---:|---|---|
| M84 Matthews, *The Philosophy of Childhood* | 3 | core-skill-cross-audit | 3/3通过 |
| M85 Kohlberg, *The Philosophy of Moral Development* | 10 | core-skill-cross-audit | 10/10通过 |
| M86 Kohlberg, *The Psychology of Moral Development* | 6 | core-skill-cross-audit（本轮补入第6项） | 6/6通过 |
| M87 Jaspers, *Was ist Erziehung?* / *Die Idee der Universität* | 3 | core-skill-cross-audit | 3/3通过 |
| M88 Hebb, *The Organization of Behavior* | 8 | core-skill-cross-audit | 8/8通过 |
| M89 Winnicott, *The Child, the Family and the Outside World* | 2 | core-skill-cross-audit | 2/2通过 |
| M90 Durkheim, *L'évolution pédagogique en France* | 5 | core-skill-cross-audit | 5/5通过 |
| M91 Comenius, *Didactica Magna* | 8 | core-skill-cross-audit | 8/8通过 |
| **合计** | **45** | **8/8书目均有交叉审计** | **45/45通过** |

45项文件均具备R/I/A1/A2/E/B六段结构、书目来源、章节锚点、来源覆盖状态、claim_status及quality_checks。

## 三、修复的结构与元数据问题

本轮共修订35项Skill文件，并同步修订M86交叉审计及状态记录。

### M84（3项）
- 原有三项文件缺少claim_status和quality_checks。
- 已补入来源主张分层与按功能定制的自检条件。
- 原著正文覆盖仍为bibliographic_and_partial_preview。

### M85（10项）
- 10项文件的结构、claim_status、quality_checks和章节锚点均通过抽查。
- 保留原有来源状态：3项accepted，7项provisional_source_limited。
- 第7、8章等候选的正文限制不因结构检查而改变。

### M86（6项）
- 六项均补齐claim_status和quality_checks；原有非规范claim_status已统一为原著明示/文本概括/操作化扩展分层。
- moral-orientation-analysis补入第2章及1976年原始论文的双层来源锚点。
- moral-stage-scoring补入第5章、附录A/B及1976年原始论文的来源锚点。
- 新增的developmental-transition-reconstruction依据第6章卷集前言概述，未取得该章连续正文；已将状态调整为provisional_source_limited，并设internal_review: passed。
- 发现旧core-skill-cross-audit只列5项，漏列第6项；已补入该Skill，明确其与阶段序列效度、跨文化验证的职责差异，并同步更新README、current-status和final-acceptance。
- 当前状态：5项accepted，1项provisional_source_limited；不得把第6章概述写成完整正文核验。

### M87（3项）
- 三项补入claim_status与按功能定制的quality_checks。
- 保留Jaspers 1923年《Die Idee der Universität》原文与Horn 1977年选编本的作者/编者层级边界。

### M88（8项）
- 八项补入claim_status与质量自检条件。
- 自检重点覆盖细胞集合、感觉均势、Hebb突触假说、学习能力、神经—行为桥接、感知学习、相位序列和短时反响/结构记忆的概念边界。
- 保留Hebb理论的历史性与推测性，不将1949年假说写成现代已证实机制。

### M89（2项）
- 两项补入claim_status与quality_checks。
- 继续区分1964年合集中的文本与Winnicott其他著作中的Holding、过渡性客体、真/假自体等理论，不倒灌其他作品。

### M90（5项）
- 五项补入claim_status与quality_checks。
- 明确区分Durkheim课程正文与Halbwachs编者导言；历史制度比较不转化为现代制度的直接处方。

### M91（8项）
- 八项补入claim_status与quality_checks。
- pansophic-curriculum-architecture补入章节及题名页/导言副文本锚点。
- teach-less-learn-more-principle补入题名页纲领句锚点，并明确它是副文本而非编号章节。
- 保留17世纪自然观、宗教目标、纪律和四级学制的历史边界。

## 四、跨Skill职责与重复审查

逐书对读对应交叉审计文件，结果如下：

- **M84**：儿童发展模型审查、儿童权利/主体尊重、童年记忆与自我连续性分工明确。
- **M85**：10项分别处理价值教育正当性、苏格拉底对话、教育目标、经验—规范桥接、正义原则、政治意识形态、死刑/宪法论证、公立学校制度边界、宗教思考和悲剧经验。7项来源受限候选继续保留状态，不因结构通过而升级。
- **M86**：阶段评分回答推理结构如何组织；四种取向回答理由关注什么；判断—行动分析研究原则、责任、决定和执行；跨文化验证比较不同文化的顺序/速度/内容；阶段序列效度审查理论结构和构念；转变重构分析个体纵向变化及表面倒退。最后一项来源受限。
- **M87**：教育形态分析、苏格拉底助产对话、权威与自由关系分析分别处理形态、过程和权威结构。
- **M88**：跨学科桥接、场均势、细胞集合、突触假说、反响/结构记忆、相位序列、感知学习和学习能力发展处于不同分析层级。
- **M89**：婴儿个体观察与照护者自然自信支持，分别处理婴儿状态识别和照护者支持条件。
- **M90**：历史社会学分析、同期制度比较、教师改革文化、课程整合、耶稣会纪律制度案例各有不同时间尺度和分析对象。
- **M91**：普遍教育机会、泛智课程、教学顺序、感官输入、少教多学、四级学制、班级年级组织和学校纪律分别处于教育权利、课程、教学、学制和学校运行层级。

本轮未发现必须合并或删除的重复Skill。M85和M86的来源受限候选仍按各自状态管理，不将内部逻辑验收等同原著内容验收。

## 五、原著覆盖限制

本组书目原有来源覆盖状态全部保留：
- M84：bibliographic_and_partial_preview；
- M85：bibliographic_and_partial_preview_with_selected_original_articles；
- M86：bibliographic_and_partial_text；
- M87：bibliographic_and_partial_text；
- M88：partial_text（约至印刷页174，后续章节未读）；
- M89：bibliographic_and_partial_text（正文约pp.1–10）；
- M90：partial_text（两卷全文可得，关键章节已核）；
- M91：partial_text（1657年拉丁文原版可得，相关章节已核，未逐页通读33章）。

结构与关联通过不代表全书逐页核验、真实课堂实验或经验效度检验完成。

## 六、结论

**M84—M91共45项Skill的结构与关联检查通过。**

本轮修复35项Skill文件的claim_status/quality_checks/章节锚点缺口，并补齐M86第6项的交叉审计和状态记录。原著文本可得范围与未读章节限制全部保留。
