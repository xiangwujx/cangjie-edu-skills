# M132—M139结构与关联复核记录（2026-12-28）

## 一、范围与数量

M132—M139共8本书、95项Skill：
- M132：15项；
- M133：5项；
- M134：10项；
- M135：9项；
- M136：10项；
- M137：10项；
- M138：20项；
- M139：16项。

## 二、结构核验结果

95/95项均具备R/I/A1/A2/E/B六段结构、name、source_book、适用的source_chapter/source_chapters定位、claim_status和quality_checks。

所有来源受限Skill均需区分书目状态与主张类型：
- status标记accepted或provisional_source_limited；
- provisional_source_limited必须同时设置internal_review: passed、acceptance_scope: internal_coherence_only和source_coverage；
- claim_status只标记original_explicit、textual_synthesis、operationalization，不得用provisional_source_limited代替主张类型。

## 三、本轮修复

本轮修订49项Skill文件的frontmatter/来源状态元数据，并为M133—M139新建专门的跨Skill职责审计文件。

### M132（15项）
- 15项均补入status、internal_review、acceptance_scope和source_coverage。
- 六项非规范claim_status（如local_method_synthesis_source_limited）统一改为`[textual_synthesis, operationalization]`。
- 15项仍保持provisional_source_limited；2002年第四版完整连续英文正文未取得。

### M133（5项）
- 五项原有status、acceptance_scope、source_coverage均已存在，补入缺少的internal_review: passed。
- 1977年第一版正文连续文本未取得；1982年修订版不作为替代文本。
- 新建并链接m133-core-skill-cross-audit，区分高等学习价值、认识论/政治基础、大学自治、学术自由和准入选拔。

### M134（10项）
- 原文件将name、description、source_chapters放在YAML frontmatter闭合标记之后，导致元数据实际处于正文。
- 已将这三类字段移入frontmatter，并补入status: provisional_source_limited、internal_review: passed、acceptance_scope: internal_coherence_only和source_coverage。
- 原先把provisional_source_limited错误写入claim_status，已改为`[textual_synthesis, operationalization]`。
- 十项均保持来源受限；1984年正文连续文本未取得。
- 新建m134-core-skill-cross-audit，区分学校整体、目标、儿童发展、课堂观察、知识公平、教师条件、隐性课程、比较、渐进改进和系统重设计。

### M135（9项）
- 原文件存在与M134相同的frontmatter错位：name、description、source_chapters在闭合标记之后。
- 已移入frontmatter，补入status、internal_review、acceptance_scope、source_coverage，并将claim_status改为`[textual_synthesis, operationalization]`。
- 九项仍保持provisional_source_limited；2009年原著连续正文未取得。
- 新建m135-core-skill-cross-audit，区分证据质量、可见学习框架、影响层级、教师反馈、课程、教学策略、效应量和改进闭环。

### M136（10项）
- 原文件存在与M134/M135相同的frontmatter错位。
- 已将name、description、source_chapters移入frontmatter，补入status、internal_review、acceptance_scope、source_coverage，并将claim_status规范为`[textual_synthesis, operationalization]`。
- 十项仍保持provisional_source_limited；1999年官方目录可核，但连续章节正文不可访问。
- 新建m136-core-skill-cross-audit，明确证据综合、知识组织、迁移、儿童发展、脑科学证据、环境、教学、教师发展、技术和研究议程的职责。

### M137（10项）
- 1806年德文初版OCR可得，导论及三编核心章节已审读。
- 十项结构、章节锚点、claim_status、quality_checks和交叉职责通过；Fraktur OCR识别误差和未完成影像级逐字校勘继续保留。
- 新建m137-core-skill-cross-audit，区分教育目的、管理/教学/训育、兴趣、教学结构、教师判断和品格形成。

### M138（20项）
- 2011年完整274页PDF文本可得，关键章节和效应已审读。
- 二十项结构、章节锚点、claim_status、quality_checks和交叉职责通过。
- 新建m138-core-skill-cross-audit，区分认知架构、负荷测量、具体教学效应、专家反转、指导渐隐和证据综合。

### M139（16项）
- 1910年原版完整公共领域英文转录可得，16章结构及核心文本已核。
- 十六项结构、章节锚点、claim_status、quality_checks和交叉职责通过。
- 新建m139-core-skill-cross-audit；明确1933年修订版的三种思维态度不倒灌进1910年原版。

## 四、交叉审计覆盖

M132原有cross-audit继续有效；M133—M139本轮各新增一份cross-audit，八本书均有专门职责审计。各报告中的Skill名称与书目目录逐项匹配。

## 五、状态汇总

| 书目 | Skill数 | accepted | provisional_source_limited |
|---|---:|---:|---:|
| M132 | 15 | 0 | 15 |
| M133 | 5 | 0 | 5 |
| M134 | 10 | 0 | 10 |
| M135 | 9 | 0 | 9 |
| M136 | 10 | 0 | 10 |
| M137 | 10 | 10 | 0 |
| M138 | 20 | 20 | 0 |
| M139 | 16 | 16 | 0 |
| **合计** | **95** | **46** | **49** |

## 六、结论

**M132—M139共95项Skill的结构与关联检查通过。** 本轮修复M132—M136共49项来源受限Skill的frontmatter和状态标注问题，并补建M133—M139七份跨Skill职责审计。

原著覆盖状态保持不变。尤其M134—M136的元数据修复只使来源限制记录规范，不提升原著正文核验等级。
