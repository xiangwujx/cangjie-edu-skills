# m60旧版7项Skill候选审计（2026-12-27）

## 审计范围

只检查仓库根目录既有的7项m60 Skills的来源声明、章节编号和候选职责。它们不属于new-library重建结果，不直接迁入新库，也不作为2014年第二版原著证据。

旧版Skills：
1. context-first-design
2. deep-learning-target
3. design-based-iteration
4. evidence-weighting
5. learning-design-loop
6. preconception-diagnosis
7. scaffolding-gradient

旧Skill的“来源文件”字段统一指向中文解析文本“R.基思·索耶《剑桥学习科学手册》.md”。本轮对Library进行语义检索，未找到该文件；不继续追查无结果路径。现有旧Skill只用于提出待核验假设。

## 已确认的结构性风险

### 1. 章节编号错误

旧版 deep-learning-target 将“评估深层理解”归入第13章。2014年第二版官方目录明确：
- 第12章：*A Learning Sciences Perspective on the Design and Use of Assessment in Education*，作者James W. Pellegrino，起始页233；
- 第13章：*Educational Data Mining and Learning Analytics*，作者Ryan Baker and George Siemens，起始页253。

因此旧Skill的章节编号或中文解析映射有误。必须以2014年第二版官方目录和章节正文重新核验，不得直接修正为“第12章方法”后就认定内容成立。

### 2. 把中文解析文本的章节结构误当原著章节结构

旧版Skills大量引用“第二节核心立论”“第三节F3/F4实践框架”“第五节五步流程”“第八节跨场景思维模型”“第十二节终极总括”等标签。这些标签并非2014年第二版目录的章节结构。它们显然属于所引用的中文解析文本的组织层级，不能作为原著章节定位。

处理规则：
- “第二节/第五节/第八节”等只作为旧解析文档内部定位，不写入原著source_chapters；
- 原著证据必须定位到2014年第二版具体章节作者、章节标题和印刷页码；
- 若某个方法由跨章节内容归纳形成，应标注为本库的跨章节综合，不冒充某位作者的单章方法。

### 3. 多人编著的作者归属风险

Sawyer是主编。除第1章、第36章及其他Sawyer署名文本外，章节观点须归属于具体作者：
- 第3章脚手架：Brian J. Reiser与Iris Tabak；
- 第5章概念转变史：Andrea A. diSessa；
- 第8章设计研究：Sasha Barab；
- 第12章评价设计：James W. Pellegrino；
- 第13章教育数据挖掘与学习分析：Ryan Baker与George Siemens；
- 第14章项目式学习：Joseph S. Krajcik与Namsoo Shin；
- 第15章问题式学习：Jingyan Lu、Susan Bridges与Cindy E. Hmelo-Silver。
不能将这些章节作者的理论和方法概括为“Sawyer提出”。

## 7项候选的初步处置

| 旧Skill | 旧版声称的主要依据 | 新版处理决定 |
|---|---|---|
| context-first-design | 第2章；第14–19章；中文解析的“情境三问” | 保留为待核验主题。第14–19章是PBL、复杂系统、具身设计、游戏等不同主题，不能先验合并为单一“情境先行”方法；逐章判断哪些是真正共享的设计原则。 |
| deep-learning-target | 中文解析的深度学习目标论；旧Skill误标第13章评估 | 暂停沿用章节映射。第12章评价设计与第13章数据挖掘/学习分析必须分开；“深度学习目标”是否为独立方法，须从第1、2、12、33、36章等相关原文验证。 |
| design-based-iteration | 第8章Design-Based Research；中文解析的“五步流程” | 保留为高优先候选。需依据Barab第8章区分设计型研究的理论框架、研究循环、设计原则产出与普通行动研究/项目迭代。 |
| evidence-weighting | 中文解析的证据加权；第12–13章评价与学习分析 | 作为跨章节证据判断候选，不能归为单章作者的统一量规。须区分评价设计、学习分析、研究证据综合和证据质量判断。 |
| learning-design-loop | 中文解析的五步闭环、跨章节综合 | 视为待验证的跨章节综合候选，不声称是Sawyer或全书明确提出的单一“五步流程”。需逐项追溯每一步的原著来源，并检查是否把不同作者的主张过度统一。 |
| preconception-diagnosis | 第5章概念转变研究史；中文解析的前概念侦测 | 保留为待核验主题。第5章作者是diSessa，须区分概念转变研究史、具体诊断方法和中文解析的教学操作化。 |
| scaffolding-gradient | 第3章Scaffolding；中文解析的“扶放收” | 保留为待核验主题。方法归属Reiser与Tabak，不归Sawyer；需检查原章是否支持旧Skill所写的撤除判据、最近发展区表述及跨领域外推。 |

## 当前结论

- 旧版7项均未迁入new-library/m60；
- 章节编号与章节作者归属存在已确认风险；
- 至少deep-learning-target的Chapter 13映射与2014年官方目录冲突；
- 其余旧Skill中的“第二节/第五节/第八节”等是中文解析文档结构，不能替代原著章节证据；
- 新版m60从2014年英语第二版重新蒸馏，旧Skills只作候选比对。

## 官方依据

- Cambridge University Press版权页与版本信息：https://assets.cambridge.org/97811070/33252/frontmatter/9781107033252_frontmatter.pdf
- Cambridge University Press官方目录：https://assets.cambridge.org/97811070/33252/toc/9781107033252_toc.pdf
- Cambridge Core书目页：https://www.cambridge.org/core/books/the-cambridge-handbook-of-the-learning-sciences/2E4224681267E61DBCE9B27630ED17BA
