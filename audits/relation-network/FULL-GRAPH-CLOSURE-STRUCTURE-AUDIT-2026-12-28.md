# 908节点全图闭合与结构检查报告

- 日期：2026-12-28
- 仓库：`xiangwujx/cangjie-edu-skills`
- 分支：`main`
- 图数据：`audits/full-library-acceptance/NETWORK-908-WORKING.json`
- Skill 源文件快照：`68b1353f9ed47fa748f0ad502a7ad96e37d4c7f0`
- 本报告基于当前主分支读取结果；不把 `new-library` 下未登记的工作文件计入正式 Skill 节点。

## 一、节点与文件闭合

| 项目 | 检查结果 |
|---|---:|
| 书目数 | 128 |
| `catalog.json` 唯一 Skill ID | 908 |
| `SKILL-INDEX.md` 登记数 | 908 |
| 正式路径 `skills/<id>/SKILL.md` | 908 |
| 网络工作快照节点 | 908 |
| 节点文件 SHA 与主分支当前文件 SHA 不一致 | 0 |
| 重复节点 ID | 0 |
| 悬空 `related_skills` 引用 | 0 |
| 悬空有类型关系引用 | 0 |

**计数纠正：**此前沿用的 907 是旧阶段统计。当前 `catalog.json`、索引、正式 Skill 文件和网络快照均为 908，后续以 908 为准。旧文件 `NETWORK-907-WORKING.json` 已删除，避免误用。

## 二、关联网络闭合

### 2.1 无类型的相邻关联

- `related_skills` 引用：3,780 条。
- 跨书引用：470 条。
- 跨书唯一 Skill 对：310 组。
- 双向互引：160 组。
- 单向引用：150 组。

单向引用不自动判为错误。该字段表达的是源 Skill 对目标 Skill 的调用/参照建议，不要求所有关联都反向重复登记。

### 2.2 有类型的关系

完成对称关系闭合后，共有 1,408 条有类型关系：

| 关系类型 | 边数 | 方向规则 |
|---|---:|---|
| `composes-with` | 1,222 | 对称 |
| `contrasts-with` | 66 | 对称 |
| `part-of` | 67 | 子项指向所属流程/整体 |
| `audited-by` | 25 | 被审对象指向审查依据/审查工具 |
| `routes-to` | 23 | 统筹流程指向可调用的专门 Skill |
| `complements` | 4 | 对称 |
| `follows` | 1 | 保留先后方向 |
| `precedes` | 2 | 保留先后方向 |

检查结果：

- 对称关系缺失反向边：0。
- 未分类关系：0。
- 重复有类型边：0。
- 自引用：0。
- 悬空目标：0。

本轮为 `composes-with`、`contrasts-with`、`complements` 补齐了 496 条反向边。没有把 `part-of`、`routes-to`、`audited-by`、`follows`、`precedes` 错误地改成对称关系。

### 2.3 连通分量

按 `related_skills` 建立无向图后：

- Skill 节点连通分量：**1**。
- 连通分量覆盖：**908/908 张 Skill**。
- 书目连通分量：**1**。
- 连通分量覆盖：**128/128 册**。

此前发现的 44 册孤立书目已逐册审查，并补入有明确学科或方法关联的跨书引用；随后又处理了 M88/M148 形成的两册独立分量。现在全库已形成一个连通分量。

## 三、跨书关联补入记录

以下为本轮补入的 47 条跨书引用。引用表示方法互补、理论参照、应用衔接或比较入口，不表示两个 Skill 等价，也不意味着每次都必须同时触发。

| 来源 Skill | 新增关联 Skill |
|---|---|
| `cangjie-m62-attunement` | `cangjie-m80-language-mediation` |
| `cangjie-m63-network-lens` | `cangjie-m155-community-of-practice` |
| `cangjie-m64-freedom-bisection` | `cangjie-m133-academic-freedom-boundary` |
| `cangjie-m65-win-win-solver` | `cangjie-m112-no-lose-method` |
| `cangjie-m70-domain-specificity-check` | `cangjie-m173-domain-transfer-test` |
| `cangjie-m74-structure-before-tool` | `cangjie-m157-debugging-culture` |
| `cangjie-m76-domination-compass` | `cangjie-m68-knowledge-politics-audit` |
| `cangjie-m77-nine-step-design-loop` | `cangjie-m60-learning-design-loop` |
| `cangjie-m78-caring-relation` | `cangjie-m79-care-education-four` |
| `cangjie-m81-instruction-leads-development` | `cangjie-m80-zpd-zone-locator` |
| `cangjie-m83-invitation-detector` | `cangjie-m175-three-nature-checkup` |
| `cangjie-m84-name-first` | `cangjie-m175-three-nature-checkup` |
| `cangjie-m85-stage-diagnosis-lens` | `cangjie-m86-stage-not-label` |
| `cangjie-m89-good-enough-care` | `cangjie-m62-attunement` |
| `cangjie-m90-social-origin-of-ideas` | `cangjie-m102-classification-audit` |
| `cangjie-m91-teach-less-learn-more` | `cangjie-m137-educative-teaching` |
| `cangjie-m93-reconceptualization-shift` | `cangjie-m94-reconceptualization-rewrite` |
| `cangjie-m96-meaning-inquiry-loop` | `cangjie-m87-maieutic-questioning` |
| `cangjie-m99-tyler-four-question-checkup` | `cangjie-m116-curriculum-theory-construction` |
| `cangjie-m100-four-layer-definition` | `cangjie-m157-debugging-culture` |
| `cangjie-m101-core-system-lens` | `cangjie-m136-deep-knowledge-triad` |
| `cangjie-m102-horizontal-vertical-discourse` | `cangjie-m156-hidden-curriculum-awareness` |
| `cangjie-m106-retrieval-practice` | `cangjie-m97-deliberate-practice-loop` |
| `cangjie-m107-productive-disequilibrium` | `cangjie-m98-cognitive-conflict-design` |
| `cangjie-m110-future-wise-nine-steps` | `cangjie-m119-backward-design` |
| `cangjie-m115-output-loop` | `cangjie-m97-deliberate-practice-loop` |
| `cangjie-m120-variance-bandwidth` | `cangjie-m132-developmental-locator` |
| `cangjie-m128-educator-quality-law` | `cangjie-m175-three-nature-checkup` |
| `cangjie-m130-understanding-as-structure` | `cangjie-m136-deep-knowledge-triad` |
| `cangjie-m131-enrichment-triad-funnel` | `cangjie-m126-capability-first-design` |
| `cangjie-m132-developmental-locator` | `cangjie-m80-zpd-zone-locator` |
| `cangjie-m141-experience-knowledge-loop` | `cangjie-m140-experience-loop` |
| `cangjie-m143-honor-lever` | `cangjie-m137-interest-diagnosis` |
| `cangjie-m144-intuition-anchoring` | `cangjie-m137-educative-teaching` |
| `cangjie-m146-secure-base-lens` | `cangjie-m62-attunement` |
| `cangjie-m149-learning-hierarchy` | `cangjie-m150-prerequisite-tree` |
| `cangjie-m153-illusion-of-competence` | `cangjie-m97-deliberate-practice-loop` |
| `cangjie-m157-debugging-culture` | `cangjie-m107-meaning-not-transferred` |
| `cangjie-m158-consequence-feedback-loop` | `cangjie-m140-experience-loop` |
| `cangjie-m160-equilibration-engine` | `cangjie-m161-disequilibrium-engine` |
| `cangjie-m164-natural-consequence` | `cangjie-m180-natural-logical-consequences` |
| `cangjie-m167-interdisciplinary-integration` | `cangjie-m116-curriculum-theory-construction` |
| `cangjie-m169-little-teacher` | `cangjie-m140-experience-loop` |
| `cangjie-m171-combination-lens` | `cangjie-m173-three-domains-audit` |
| `cangjie-m88-dual-trace-memory` | `cangjie-m153-sleep-consolidation` |
| `cangjie-m148-component-diagnosis` | `cangjie-m149-task-analysis` |
| `cangjie-m148-novelty-automatization` | `cangjie-m138-scaffolding-fading` |

## 四、循环关系检查

排除本身具有对称语义的三类关系后，仍有 4 个强连通分量：

1. M173：`three-domains-audit` 与 `five-question-domain-loop`。
2. M74：`structure-before-tool` 与 `tech-intervention-loop`。
3. M81：`foreign-theory-critique` 与 `five-step-translation-loop`。
4. M96：`inverted-pyramid-audit` 与 `meaning-inquiry-loop`。

逐项检查后，这四组均由两种关系共同构成：专门 Skill 作为组成部分归属于统筹流程（`part-of`），统筹流程又将任务路由至专门 Skill（`routes-to`）。这是模块归属与调用关系形成的结构闭环，不是执行步骤互相等待的死循环。

目前没有发现纯执行依赖关系中的循环。四组关系保留，不为消除图论上的强连通分量而破坏真实的编排语义。

## 五、无显式类型关系的节点

有 13 张 Skill 没有单独的有类型 `relations` 出边：

- M116：12 张专门 Skill；均有来自 `cangjie-m116-course-analysis-five-step` 的 `routes-to` 入边。
- M160：`cangjie-m160-operation-structure-audit`；有 5 条有效的同书关联，但当前没有有类型关系的入边或出边。

此前列入此项的 M173 `symbol-system-lens` 已不再属于无类型关系节点；当前快照中该节点已有有类型关系。

这些节点均有有效的 `related_skills` 引用，因此不属于孤立节点。M116统筹流程已补入指向17张专门Skill的 `routes-to` 关系，因此12张子Skill虽无有类型出边，仍有明确的有类型入边。M160操作结构审计保留为独立分析节点；其五条同书关联暂不强行改写成 `composes-with` 或 `part-of`，避免错误赋予关系语义。

### 5.1 13张无有类型出边节点的语义复核结论

逐项回读当前网络快照及对应Skill文件后，结论如下：

- M116的12张专门Skill均有来自统筹流程的 routes-to 入边；它们是按具体问题条件调用的专门模块。没有足够依据把每张都改成 part-of 或 composes-with，因此保留单向路由关系，不制造双向关系。
- M160的 operation-structure-audit 是独立诊断Skill，有5条有效同书关联；其职责是判断操作结构、可逆性和不变量。当前没有明确的统筹路由职责，故不补造有类型边。
- 其余关系由相关Skill已有的有类型边和 related_skills 表达，未发现悬空引用或孤立节点。

**结论：**13张无有类型出边节点均已完成语义复核；现有关系足以表达其位置，不需要为追求“每个节点都有类型边”而强行补边。


## 六、重复触发与边界审查

对 908 张 Skill 的触发描述做了精确重复和文本相似候选扫描：

- 完全相同的触发描述：0 组。
- 文本相似候选：23 组（字符三元组相似度阈值 0.22，仅用于筛查，不等同于重复判定）。

优先复核的候选包括：

| 候选 Skill | 主要边界 |
|---|---|
| M136 `four-lens-design` / M95 `four-centered-audit` | 设计框架与诊断审计 |
| M58 `structure-teaching-loop` / M60 `learning-design-loop` | 学科结构与螺旋组织；学习科学证据与迭代 |
| M159 `monologue-respect` / M80 `private-speech-protection` | 是否介入的教育立场；私语的认知发展功能 |
| M59 `guided-fading` / M60 `scaffolding-gradient` | 练习中的指导与反馈；支架强度和撤除梯度 |
| M103 `disequilibrium-design` / M98 `cognitive-conflict-design` / M161 `disequilibrium-engine` | 教学冲突设计；冲突强度调节；认知结构变化机制 |
| M93 `reconceptualization-shift` / M94 `reconceptualization-rewrite` | 问题层级转向；具体改写流程 |
| M113 `two-dimension-objective` / M150 `performance-objective` | 目标的内容—行为维度；可测性能目标的编写 |
| M149 `learning-hierarchy` / M150 `prerequisite-tree` | 学习结果层级；任务与先决条件依赖图 |
| M175 `three-nature-checkup` / M176 `three-dimension-model` | 课堂复盘工具；思维理论结构 |
| M136 `prior-knowledge-diagnosis` / M61 `concept-change-loop` | 前概念诊断；概念转变过程 |

### 6.1 本轮触发边界收窄

根据相似候选的实际用途，对 49 张 Skill 的触发描述补充或收窄了明确的跨Skill边界，避免只凭共同关键词触发整组工具：

- M88/M148：引文、口号传播核验 vs 理论/定义的可证伪性。
- M159/M80：是否应介入自言自语 vs 私语的认知发展功能。
- M59/M60：引导练习与反馈撤除 vs 一般支架强度校准。
- M103/M98/M161：教学任务中的图式失衡 vs 冲突情境/强度设计 vs 认知结构变化机制。
- M58/M60：学科结构与螺旋课程设计 vs 学习科学证据驱动的设计迭代。
- M136/M95：四中心学习环境设计 vs 既有环境的四中心审计。
- M93/M94：理论取向转变 vs 研究问题的具体改写。
- M113/M150：课程目标双维表达 vs 可测性能目标编写。
- M149/M150：学习结果层级 vs 任务先决条件依赖图。
- M175/M176：具体课堂复盘工具 vs 三维思维理论结构。
- M136/M61/M119：前概念诊断 vs 概念转变过程 vs 误解驱动的任务路径。

- M149/M150：结果类型诊断 vs 五类结果的条件匹配；任务分解 vs 性能目标编写。
- M121/M168：空间布局与第三位教师 vs 环境丰富化与发展机会。
- M109/M60：单课五步设计 vs 学习科学证据驱动的迭代设计。
- M155/M162：合法边缘性参与理论 vs 具体共同体参与地图。
- M112/M65：Gordon方法III的需求协商 vs 儿童自主情境中的共同问题重述。
- M110/M77：未来导向课程设计 vs 一般课程/培训的整体设计改造。
- M93/M94：教师成长反思与自我研究 vs 课程自传研究材料生产。
- M136/M149：迁移桥接的教学设计 vs 迁移发生与否的变式测评。
- M110/M119：真实理解表现任务设计 vs 六侧面理解证据诊断。

边界修订后再次扫描，完全相同的触发描述仍为 **0 组**，相似候选仍为 **23 组**。候选数量不下降不代表修订无效：本次修订针对的是触发后的责任边界，而不是抹掉共同领域词汇。最终是否应同时触发，仍需用具体用户请求进行场景测试。

M88与M148均有 `falsifiability-audit` 同名 Skill，但对象不同：M88侧重科学口号、引文和传播主张是否被误引或简化；M148侧重理论、定义和产品主张能否被判错，尤其检查循环定义。该组保留为领域化专门工具，不合并。

上述候选不直接判定为重复。下一轮应以实际触发测试区分“应同时调用”“二选一调用”和“触发边界需要进一步收窄”，避免只依据名称或相似词合并。


### 6.2 23组场景桌面回归测试

已逐条对23组候选输入与当前生效的Skill触发描述、边界说明进行人工判读。初测发现7张Skill的主触发描述仍过宽，已完成修订并同步908节点网络快照。修订后，23/23组候选场景在桌面判读中均能区分预期A侧与B侧任务。

具体输入、判据、初测问题和逐项判读结果见：

`audits/relation-network/TRIGGER-OVERLAP-REGRESSION-CASES-2026-12-28.md`

**证据限定：**这是人工桌面场景测试，不是ChatGPT内部Skill路由器的运行时测试。仓库当前没有发现可调用的独立路由运行器或路由日志接口；因此同义改写稳定性、真实触发命中率和误触发率仍未验证。

## 七、当前验收结论

**全图结构闭合：通过。**

通过范围：
- 908 个正式节点与文件 SHA 一致；
- 128 册全部进入同一关联连通分量；
- 3,780 条相邻引用全部有目标；
- 1,408 条有类型关系完成悬空、重复、自引用和对称闭合检查；
- 对称关系反向边完整；
- 4 组强连通关系已按编排语义解释，不属于执行依赖死循环；
- 44 册此前孤立书目均已建立有依据的跨书入口。

**尚未宣告完成的项目：**23组触发候选的真实运行时路由测试、同义改写稳定性测试和真实用户盲测。13张无有类型出边节点的语义复核已完成，结论为保留现状，不强行补边。上述未完成项目不影响本轮节点闭合和连通性通过。

## 八、触发回归测试材料

23 组候选已整理成独立测试用例文件，分别提供应触发A、应触发B的自然语言输入及路由判据：

`audits/relation-network/TRIGGER-OVERLAP-REGRESSION-CASES-2026-12-28.md`

该文件是待执行的回归测试集，不把人工编制用例误记为运行时测试通过。

### 6.3 同义改写变体桌面测试

在23组原场景之外，另编制23组语义等价的变体输入，共46条A/B侧输入。逐条按当前触发描述与边界说明进行人工判读，46/46条均符合预期分工。该结果仍属于桌面判读，不是实际路由器运行数据。

变体用例文件：

`audits/relation-network/TRIGGER-OVERLAP-VARIANT-TESTS-2026-12-28.md`

### 6.4 跨Skill组合调用顺序测试

另编制10组明确包含两个阶段的组合任务，逐项检查是否按“诊断→设计”“分类→条件配置”“任务设计→证据评价”“促进→验收”等顺序调用，并设置不应额外启动的条件Skill。人工桌面判读结果为10/10组通过。

用例文件：

`audits/relation-network/CROSS-SKILL-SEQUENCE-TESTS-2026-12-28.md`

该测试仍未调用真实路由器，不能据此宣称运行时调用顺序已通过。

### 6.5 上下文继承与多轮调用压力测试

新增15组多轮对话场景，覆盖：

- 省略表达下的前文条件继承；
- 诊断→设计、分类→条件匹配、促进→验收等阶段衔接；
- 同一主题下任务目标改变；
- 新项目与旧项目的上下文隔离；
- “继续”“它”“这个”等指代的唯一性判断；
- 必要输入缺失时的停止与澄清；
- 已完成阶段不重复调用、未提出的下游阶段不自动扩散。

测试规范与逐组预期见：

`audits/relation-network/MULTITURN-CONTEXT-STRESS-TESTS-2026-12-28.md`

人工桌面判读：15/15组的预期处理规则明确且与现有Skill职责边界一致。该结果是测试用例审查，不是实际多轮路由运行结果。

**架构边界发现：**Skill的description可以定义单个任务的职责，但无法独立保证跨轮状态保持、活动任务选择、项目隔离和指代消歧。这些能力必须由路由/对话编排层实现。当前仓库根目录仅有框架、索引和目录文件，未发现 `.github/workflows`、路由器/dispatcher实现或可执行多轮测试入口；因此暂不能进行真实运行时压力测试。

### 6.6 口语、混合语言与噪声输入压力测试

新增12组输入，覆盖口语表达、英文触发短语、中英混合、否定限定、引用Skill编号以及用户明确排除某个下游任务的情况。人工桌面判读为12/12组符合预期职责边界。

用例文件：

`audits/relation-network/LANGUAGE-NOISE-AND-NEGATION-STRESS-TESTS-2026-12-28.md`

本测试确认的规则是：关键词只能作为线索，必须结合任务动词、对象、阶段、否定限定和前文已知条件判断。该结果不代表实际模型在噪声输入下的运行时准确率。

### 6.7 908节点触发元数据完整性抽查

基于当前908节点网络快照，对触发相关字段进行全量字段级扫描：

| 字段/异常 | 结果 |
|---|---:|
| description 字段缺失或为空 | 0 |
| trigger 字段缺失或为空 | 0 |
| tags 为空 | 0 |
| source_book 为空 | 0 |
| related_skills 字段缺失或为空 | 0 |
| 自引用 | 0 |
| related_skills 列表内重复目标 | 0 |

另有13张M116专门Skill的description短于80字符，但其trigger字段均有明确任务条件；4张Skill的trigger短于50字符，逐项检查后均为完整、具体的任务句，不属于空触发或占位描述。因此不为追求字数而扩写。

**结论：**本轮未发现需要修改的触发元数据完整性问题。该检查证明字段存在和基本非空，不等同于语义质量或真实路由命中率验收。


## 九、方法逻辑审计阶段补充（2026-12-28）

进入全库方法逻辑闭合审计后，首批选择M58—M60共21张Skill逐项回读正文。20张完成针对性方法修订，M58 intuition-guard经审查暂不修改。修订涉及目标—证据匹配、结构提取判据、迁移测量、支架动态撤除、前概念侦测、情境设计、研究迭代与流程回退。逐项记录见：

- `audits/method-closure/METHOD-LOGIC-CLOSURE-AUDIT-BATCH-01-2026-12-28.md`
- `audits/method-closure/METHOD-LOGIC-CLOSURE-AUDIT-BATCH-02-2026-12-28.md`
- `audits/method-closure/METHOD-LOGIC-CLOSURE-REPAIR-LOG-2026-12-28.md`

因Skill正文更新，`NETWORK-908-WORKING.json` 中20个对应节点的文件SHA已刷新并回读核验。网络边、节点数及关联关系未因本轮方法修订而改变。快照中的 `generated_from_tree` 保留原图构建时的基树SHA，新增 `sha_refresh_date` 和说明字段区分“图构建基树”与“Skill文件SHA刷新”。

**边界：**本节只记录M58—M60的第一阶段方法逻辑审计，不表示908张Skill的方法逻辑已经完成全量验收。下一步需对M58—M60修订后的组合调用链进行回归，再按目录顺序扩展到后续书目。


### 方法逻辑审计继续推进：M61—M62

在M58—M60第一批之后，已继续完成M61、M62共14张Skill正文审查：
- M61：7张均已审查，5张针对性修订；
- M62：7张均已审查，6张针对性修订；
- M61—M62审计记录分别见 `audits/method-closure/METHOD-LOGIC-CLOSURE-AUDIT-M61-2026-12-28.md` 与 `audits/method-closure/METHOD-LOGIC-CLOSURE-AUDIT-M62-2026-12-28.md`。

本轮重点处理了五变量模型的乘法化断言、知识建构中的强制逐轮改写、元认知校准中的强制双向偏差、项目支架的固定数量/迁移门槛，以及婴幼儿互动技能中的强制分类、固定脚本、观察推断混淆和非自愿表达要求。

网络快照中的11个新增修订节点SHA已刷新。图的908节点和关系数量保持不变；原 `generated_from_tree` 仍指向图构建时的基树，当前Skill文件SHA以快照各节点 `sha` 为准。


### 方法逻辑闭合阶段性覆盖：M58—M67

截至本轮，已按目录完成M58—M67十本书、70张Skill的正文方法逻辑审查：

| 书目范围 | Skill数 | 针对性修订 | 审计记录 |
|---|---:|---:|---|
| M58—M60 | 21 | 20 | BATCH-01、BATCH-02及REPAIR-LOG |
| M61 | 7 | 5 | `METHOD-LOGIC-CLOSURE-AUDIT-M61-2026-12-28.md` |
| M62 | 7 | 6 | `METHOD-LOGIC-CLOSURE-AUDIT-M62-2026-12-28.md` |
| M63 | 7 | 7 | `METHOD-LOGIC-CLOSURE-AUDIT-M63-2026-12-28.md` |
| M64 | 7 | 7 | `METHOD-LOGIC-CLOSURE-AUDIT-M64-2026-12-28.md` |
| M65 | 7 | 7 | `METHOD-LOGIC-CLOSURE-AUDIT-M65-2026-12-28.md` |
| M66 | 7 | 7 | `METHOD-LOGIC-CLOSURE-AUDIT-M66-2026-12-28.md` |
| M67 | 7 | 7 | `METHOD-LOGIC-CLOSURE-AUDIT-M67-2026-12-28.md` |
| **合计** | **70** | **66** | — |

4张未修改的Skill经本轮检查暂时保留：M58 intuition-guard、M61 concept-change-loop、M61 design-research-loop、M62 recognition-conditions-audit。保留不等于原著正文或全部引文已核验。

M58—M60组合流程完成10个桌面场景回归；M63—M67完成12个桌面场景回归。两组均为人工判读，不是运行时路由准确率测试。

**重要边界：**本轮方法逻辑审查已覆盖70张Skill，不代表908张全库方法逻辑验收完成。下一步继续按目录进入M68及后续书目；各书原著正文可得范围仍按单张Skill的source_edition/source_chapter字段分别记录，不能把方法逻辑自洽等同于原著核验通过。


## 2026-12-28增量同步说明

M101整改后，旧“双案例并置”Skill已标记退役，并从其自身及调用方的有类型关系中撤销两条过期有向边。网络快照同步更新；当前仍为908个节点，活动文件与快照SHA一致，related_skills无悬空目标。全图有类型关系计数由1,410调整为1,408。