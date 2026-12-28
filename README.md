# 仓颉 Skill 库 · 教育学

> 128 本教育学经典名著。Skill 数量按每本原著中可独立迁移的方法单元确定，不设每本固定数量上限。
> 遵循仓颉 RIA++ 蒸馏范式，与本地数学/统计仓颉 Skill 库（m01–m57）同构。

- 方法论框架：见 `FRAMEWORK.md`（能力分层与工作线）
- m116《课程理论》体系重构：见 `audits/m116/SYSTEM-ARCHITECTURE.md`（十八项 Skill 的职责边界、调用顺序与理论归属控制）
- m116《课程理论》教材溯源：见 `audits/m116/SOURCE-MAP.md`（2020第二版正式目录、1996初版页码及版本使用边界）
- m116《课程理论》平行一手论文：见 `audits/m116/PRIMARY-SOURCE-1994-PARADIGMS.md`（施良方1994年课程探究范式论文，作为第八至十章的理论来源对照）
- m116《课程理论》结项记录：见 `audits/m116/COMPLETION-RECORD.md`（现有条件下结项范围与证据边界）
- m116《课程理论》缺口审查：见 `audits/m116/GAP-ANALYSIS.md`（结项状态、保留限制及证据边界）
- 全库索引：见 `SKILL-INDEX.md`（按册索引＋按主题词索引，由 `tools/mkindex2.py` 从 `catalog.json` 生成）
- 跨书整体验收：见 `new-library/sources/cross-book-audit-master-index-2026-12-28.md`（36份主题审计报告目录、版本替代记录、审计边界与后续待办）
- 结构与元数据核验：见 `new-library/sources/education-library-structure-metadata-audit-2026-12-28.md`（128个书目、908张Skill的阶段性目录一致性检查；当前908节点状态见 `audits/relation-network/FULL-GRAPH-CLOSURE-STRUCTURE-AUDIT-2026-12-28.md`）

## 规模

- 书籍：128 本（编号段 m58–m186，m105 未登记）
- Skill：当前 catalog.json 与 SKILL-INDEX.md 均登记 908 个 Skill；以实际文件核验结果为最终依据。
- 蒸馏日期：2026-12-18（末本 m186 补入于 2026-12-22，本索引 2026-12-23 校数）
- 结构：每个 Skill 含 frontmatter + R/I/A1/A2/E/B 六段 + 相关 skills + 审计信息

## 使用方式

将 skills/ 下的目录整体复制到 ~/.workbuddy/skills/，即可被 WorkBuddy 加载。

## 书目索引

| 编号 | 书名 / 作者 | 已识别的 Skill |
|---|---|---|
| m58 | 《教育过程》 杰罗姆·西摩·布鲁纳 | m58-four-principles-audit, m58-guided-discovery, m58-honest-translation, m58-intuition-guard, m58-spiral-curriculum, m58-structure-lens, m58-structure-teaching-loop |
| m59 | 《首要教学原理》 M. 戴维·梅里尔 | m59-activation-interface, m59-demonstration, m59-five-question-audit, m59-guided-fading, m59-integration-transfer, m59-problem-centered, m59-ripple-design |
| m60 | 《剑桥学习科学手册》 R. 基思·索耶 | m60-context-first-design, m60-deep-learning-target, m60-design-based-iteration, m60-evidence-weighting, m60-learning-design-loop, m60-preconception-diagnosis, m60-scaffolding-gradient |
| m61 | 《剑桥学习科学手册（第3版）》 R.基思·索耶（主编） | m61-cognitive-apprenticeship, m61-concept-change-loop, m61-design-research-loop, m61-five-variables-lens, m61-knowledge-building-version, m61-metacognition-calibration, m61-scaffolding-fading |
| m62 | 《婴幼儿的人际世界》 丹尼尔·N.斯特恩 | m62-attunement, m62-core-self-four-pillars, m62-four-selves-map, m62-language-split, m62-micro-analysis, m62-recognition-conditions-audit, m62-rig-interaction-format |
| m63 | 《连通主义学习理论》（论文 Connectivism: A Learning Theory for the Digital Age） 乔治·西蒙斯 | m63-connectivism-boundary-guard, m63-decision-trace, m63-know-where-three-step, m63-network-lens, m63-pipeline-audit, m63-self-org-condition-design, m63-weak-tie-bridge |
| m64 | 《教育与宗教的冲突》 井上哲次郎 | m64-axiom-audit, m64-binary-pressure-test, m64-case-representativeness, m64-freedom-bisection, m64-institutional-echo, m64-invented-tradition, m64-polemic-triage |
| m65 | 《主权儿童》 亚伦·斯图普尔 | m65-knowledge-sovereignty-lens, m65-opt-out-legitimacy, m65-rule-reflexivity-audit, m65-scarcity-disenchantment, m65-third-space-blast, m65-voluntary-indicator, m65-win-win-solver |
| m66 | 《教师作为知识分子：迈向批判教育学》 亨利·A.吉鲁 | m66-counter-memory, m66-critical-possibility-gate, m66-hidden-curriculum-reader, m66-language-audit, m66-transformative-intellectual, m66-two-languages, m66-voice-resistance-lens |
| m67 | 《构建心智》(Making Minds) 亨利·M.威尔曼 | m67-concept-vs-performance, m67-cultural-calibration, m67-five-task-scale, m67-language-scaffold, m67-level-ladder, m67-theory-of-mind-window, m67-theory-theory-lens |
| m68 | 《批判教育学》 亨利·吉鲁 | m68-border-crossing-pedagogy, m68-educated-hope, m68-hidden-curriculum-lens, m68-ideological-critique, m68-knowledge-politics-audit, m68-resistance-reading, m68-transformative-intellectual |
| m69 | 《去学校化社会》 伊万·伊利奇 | m69-concept-reversal-audit, m69-diagnosis-solution-gap-audit, m69-epimethean-limit-check, m69-hidden-curriculum-decode, m69-institution-spectrum-lens, m69-learning-web-design, m69-radical-monopoly-test |
| m70 | 《核心知识：人类先天的认知结构》 伊丽莎白·斯林·斯佩尔克 | m70-building-blocks-lens, m70-combination-flexibility, m70-cross-species-convergence, m70-domain-specificity-check, m70-evidence-weight-audit, m70-five-step-discovery-loop, m70-signature-limits-diagnosis |
| m71 | 《学习革命：教室与学校的未来形象》 佐藤学（徐国兴、于莉莉译） | m71-exploratory-dialogue, m71-gradual-reform-path, m71-shared-challenging-design, m71-tech-amplifier-law, m71-three-principles-lens, m71-three-subsystems-lens, m71-vision-leadership |
| m72 | 《教师花传书》 佐藤学（陈静静译、钟启泉审校） | m72-classroom-event-research, m72-collegial-fact-culture, m72-craft-body-practice, m72-five-direction-learning, m72-flower-seed-diagnosis, m72-listening-base, m72-positioning-awareness |
| m73 | 《静悄悄的革命》 佐藤学（李季湄译） | m73-listening-first-protocol, m73-listening-journal-audit, m73-moist-classroom-lens, m73-non-evaluative-observation, m73-relationship-rebuild-sevensteps, m73-subjectivity-myth-audit, m73-triple-dialogue-sequencing |
| m74 | 《教育技术学》 何克抗、李文光 | m74-balanced-design, m74-definition-waypoint, m74-dual-subject-configuration, m74-experiment-touchstone, m74-five-category-skeleton, m74-structure-before-tool, m74-tech-intervention-loop |
| m75 | 《终身教育引论》 保尔·朗格朗 | m75-challenge-inventory, m75-dialogic-closure, m75-four-forces-audit, m75-integration-principle, m75-learn-to-learn, m75-multi-channel-supply, m75-stock-flow-reframe |
| m76 | 《被压迫者教育学》 保罗·弗莱雷 | m76-banking-diagnostic, m76-consciousness-ladder, m76-dialogue-five-conditions, m76-domination-compass, m76-liberation-nine-step, m76-praxis-spiral, m76-thematic-investigation |
| m77 | 《我们如何学习》 克努兹·伊列雷斯 | m77-barrier-unblock, m77-kolb-cycle-check, m77-learning-type-diagnostic, m77-nine-step-design-loop, m77-nonlearning-detective, m77-tacit-channel, m77-triadic-checkup |
| m78 | 《始于家庭：关怀与社会政策》 内尔·诺丁斯 | m78-caring-relation, m78-concept-rebuttal, m78-home-conditions-audit, m78-inversion-method, m78-needs-distinction, m78-place-lens, m78-relational-self |
| m79 | 《学会关心》 内尔·诺丁斯 | m79-care-completion-check, m79-care-critique-audit, m79-care-education-four, m79-engrossment-listening, m79-ethical-care-recall, m79-motivational-displacement, m79-relation-first-lens |
| m80 | 《思维与语言》 列夫·谢苗诺维奇·维果茨基 | m80-concept-dual-track, m80-concept-formation-stages, m80-internalization-from-outside-in, m80-language-mediation, m80-private-speech-protection, m80-scaffold-fade-rhythm, m80-zpd-zone-locator |
| m81 | 《教育心理学》 列夫·谢苗诺维奇·维果茨基 | m81-five-step-translation-loop, m81-foreign-theory-critique, m81-instruction-leads-development, m81-stimulus-history-diagnosis, m81-teachability-design, m81-use-before-manual-reading, m81-version-boundary-citation |
| m82 | 《社会中的心理》 列夫·维果茨基 | m82-internalization-two-stage, m82-mediation-boundary-guard, m82-mediation-triangle, m82-steelman-pairing-critique, m82-symbol-ladder-design, m82-unit-double-stimulation, m82-zpd-calibration |
| m83 | 《幼童与哲学》 加雷斯·B·马修斯 | m83-five-six-window, m83-invitation-detector, m83-playmate-cultivation, m83-probe-over-answer, m83-text-juxtaposition, m83-underestimation-alert, m83-wonder-archive |
| m84 | 《童年哲学》 加雷斯·B·马修斯 | m84-amnesia-return, m84-gauge-domain-audit, m84-literature-art-lens, m84-mutual-liberation, m84-name-first, m84-no-standard-age, m84-rights-subject |
| m85 | 《道德教育的哲学》 劳伦斯·柯尔伯格 | m85-dilemma-interview, m85-just-community, m85-moral-critical-four, m85-ought-from-is, m85-plus-one-dialogue, m85-reversibility-test, m85-stage-diagnosis-lens |
| m86 | 《道德发展阶段》 劳伦斯·科尔伯格 | m86-conflict-restoration-five-step, m86-judgment-action-gap, m86-reason-structure-extraction, m86-six-fallacy-audit, m86-stage-not-label, m86-three-line-reading, m86-withdrawal-condition |
| m87 | 《什么是教育》 卡尔·西奥多·雅斯贝尔斯 | m87-authority-yielding, m87-bildung-soaking, m87-maieutic-questioning, m87-nine-step-loop, m87-outsourcing-audit, m87-soul-signal-watch, m87-type-diagnosis |
| m88 | 《行为的组织》 唐纳德·奥尔丁·赫布 | m88-bridging-construction, m88-cell-assembly-lens, m88-dual-trace-memory, m88-falsifiability-audit, m88-hebbian-coactivation, m88-perceptual-learning-window, m88-phase-sequence-attention |
| m89 | 《育儿劝告：孩子、家庭与大千世界》 唐纳德·温尼科特（D. W. Winnicott） | m89-alone-in-presence, m89-good-enough-care, m89-holding-before-explanation, m89-non-deprivation-handoff, m89-reverse-the-rule, m89-transitional-space, m89-true-false-self-detect |
| m90 | 《教育思想的演进》 埃米尔·涂尔干（Émile Durkheim） | m90-discipline-vs-whole, m90-educate-for-person, m90-five-step-genealogy, m90-school-as-social-organ, m90-social-origin-of-ideas, m90-socialization-lens, m90-teleology-four-critiques |
| m91 | 《大教学论》 夸美纽斯 | m91-bounded-discipline, m91-class-teaching-system, m91-four-tier-system, m91-imitate-nature, m91-intuition-first, m91-pansophic-minimal-set, m91-teach-less-learn-more |
| m92 | 《自驱型成长》 威廉·斯蒂克斯鲁德、奈德·约翰逊 | m92-consultant-parent, m92-decision-boundary, m92-downtime-recovery, m92-intrinsic-motivation-three, m92-non-anxious-presence, m92-nuts-stressors, m92-stress-control-lens |
| m93 | 《自传、政治与性别：1972—1992课程理论论文集》 威廉·F·派纳 | m93-autobiography-triangulation, m93-currere-four-stages, m93-key-scene-rewriting, m93-reconceptualization-shift, m93-self-political-lens, m93-steelman-then-refute, m93-transfer-boundary-audit |
| m94 | 《理解课程：历史与当代课程话语研究导论》 威廉·F·派纳、威廉·M·雷诺兹、帕特里克·斯莱特里、彼得·M·陶布曼 | m94-conversation-facilitation, m94-currere-four-step, m94-discourse-positioning, m94-hundred-year-checkup, m94-reconceptualization-rewrite, m94-relevance-crisis-test, m94-winner-history-audit |
| m95 | 《人是如何学习的：大脑、心理、经验及学校》 安·L·布朗、约翰·D·布兰斯福特（主编） | m95-big-idea-anchor, m95-conditionalized-knowledge, m95-evidence-teaching-loop, m95-four-centered-audit, m95-metacognition-check, m95-prior-conception-probe, m95-transfer-audit |
| m96 | 《教育的终结》 安东尼·T.克龙曼 | m96-end-narrative-triage, m96-golden-age-audit, m96-great-conversation, m96-inverted-pyramid-audit, m96-meaning-inquiry-loop, m96-meaning-window-alert, m96-triple-expulsion-diagnosis |
| m97 | 《刻意练习：如何从新手到大师》 安德斯·艾利克森（与罗伯特·普尔合著） | m97-deliberate-practice-loop, m97-mental-representation-engine, m97-naive-practice-detector, m97-plateau-breaking, m97-stretch-zone-locator, m97-talent-myth-dismantler, m97-three-f-self-training |
| m98 | 《学习的本质》 安德烈·焦尔当 | m98-allosteric-learning-lens, m98-cognitive-conflict-design, m98-cross-context-mobilization, m98-meaning-forging, m98-prior-conception-diagnosis, m98-questioning-culture, m98-social-confrontation |
| m99 | 《后现代课程观》 小威廉姆·E·多尔 | m99-four-r-audit, m99-recursion-design, m99-relation-weaving, m99-rigor-anchor, m99-self-organization-boundary, m99-track-to-conversation, m99-tyler-four-question-checkup |
| m100 | 《教育与技术：关键议题与争论》 尼尔·塞尔温 | m100-digital-native-myth-debunk, m100-four-layer-definition, m100-hundred-year-analogy, m100-hype-cycle-positioning, m100-institutional-assumption-audit, m100-second-level-divide, m100-three-question-audit |
| m101 | 《核心认知及其超越：物理知识与数量知识的获得》 勒内·巴亚尔容、苏珊·凯里 | m101-bootstrapping-bridge, m101-core-system-lens, m101-domain-split-design, m101-dual-case-juxtaposition, m101-dual-system-number, m101-logic-triad-audit, m101-within-core-calibration |
| m102 | 《教育、符号与控制》 巴兹尔·伯恩斯坦 | m102-classification-audit, m102-code-switching-awareness, m102-device-three-rules, m102-explicit-implicit-spectrum, m102-framing-audit, m102-horizontal-vertical-discourse, m102-pedagogic-rights |
| m103 | 《学习与认知发展》 巴尔贝·英海尔德、赫梅林·辛克莱、玛格丽特·博维尔 | m103-action-before-verbal, m103-disequilibrium-design, m103-leverage-concept, m103-nine-step-loop, m103-substructure-diagnosis, m103-transitional-window, m103-verbal-bubble-test |
| m104 | 《国际学习科学手册》 弗兰克·费舍尔、辛迪·赫梅洛-西尔弗、苏珊·戈德曼、彼得·赖曼（主编） | m104-air-epistemic-audit, m104-design-based-research, m104-dialectical-reduction, m104-evidence-chain-budget, m104-four-gears-loop, m104-scaffolding-fading, m104-shared-regulation |
| m106 | 《认知天性：让学习轻而易举的心理学规律》 彼得·C.布朗、亨利·L.罗迪格三世、马克·A.麦克丹尼尔 | m106-desirable-difficulties, m106-elaboration-generation, m106-fluency-calibration, m106-interleaving-variation, m106-retrieval-practice, m106-science-learning-loop, m106-spacing-schedule |
| m107 | 《激进建构主义》 恩斯特·冯·格拉塞斯费尔德 | m107-construct-audit, m107-construct-five-steps, m107-error-archaeology, m107-meaning-not-transferred, m107-productive-disequilibrium, m107-second-order-observation, m107-viability-over-truth |
| m108 | 《礼记·学记》 戴圣（编；旧题乐正克，传疑） | m108-five-step-reading-audit, m108-four-faults-remedy, m108-question-bell-rhythm, m108-shanyu-three-rules, m108-teaching-learning-growth, m108-yushi-sunmo, m108-zangxiuxiyou-rhythm |
| m109 | 《教育心理学：认知观点》 戴维·保罗·奥苏贝尔 | m109-advance-organizer, m109-anchor-diagnosis, m109-assimilation-typing, m109-differentiation-integration, m109-five-step-lesson-loop, m109-forgetting-rediagnosis, m109-meaning-form-matrix |
| m110 | 《为未知而教，为未来而学》 戴维·珀金斯 | m110-driver-culture-handover, m110-future-wise-lens, m110-future-wise-nine-steps, m110-hidden-games-reveal, m110-lifeworthy-audit, m110-understanding-performance, m110-whole-game-design |
| m111 | 《数学觉醒》 戴维·贝西 | m111-child-pose, m111-fear-diagnosis, m111-mental-image-anchor, m111-motor-skill-practice, m111-official-secret-lens, m111-system3-loop, m111-writing-as-thinking |
| m112 | 《P.E.T.父母效能训练》 托马斯·戈登 | m112-active-listening, m112-behavior-window, m112-i-message, m112-no-lose-method, m112-roadblock-scan, m112-shifting-gears, m112-values-vs-needs |
| m113 | 《课程与教学的基本原理》 拉尔夫·温弗雷德·泰勒 | m113-double-filter, m113-evaluation-as-contrast, m113-experience-not-content, m113-four-questions-loop, m113-objective-three-sources, m113-organization-three-principles, m113-two-dimension-objective |
| m114 | 《价值与教学》 拉斯、哈明、西蒙 | m114-clarifier-boundary, m114-clarifying-questions, m114-concept-surgery, m114-seven-criteria-test, m114-value-confusion-symptoms, m114-value-indicators-split, m114-verifiable-action |
| m115 | 《学会学习》 斋藤孝 | m115-isolation-method, m115-learning-fit-diagnosis, m115-mismatch-attribution, m115-naming-method, m115-need-verify, m115-output-loop, m115-trial-match-learning |
| m116 | 《课程理论：课程的基础、原理与问题》 施良方 | m116-alignment-chain, m116-course-analysis-five-step, m116-definition-awareness, m116-evaluation-mode, m116-implementation-orientation, m116-paradigm-positioning, m116-three-foundation-audit |
| m117 | 《教育目标分类学》 本杰明·塞缪尔·布卢姆 | m117-affective-internalization, m117-alignment-audit, m117-behavioral-objective, m117-cognitive-ladder, m117-level-distribution-audit, m117-taxonomy-humility, m117-verb-level-diagnosis |
| m118 | 《教育的文化》 杰罗姆·西摩·布鲁纳 | m118-culture-nine-step-loop, m118-culture-toolkit-lens, m118-folk-pedagogy-diagnosis, m118-knowing-by-doing, m118-narrative-lens, m118-possibility-audit, m118-three-time-curriculum |
| m119 | 《追求理解的教学设计》 格兰特·威金斯、杰伊·麦克泰 | m119-backward-design, m119-big-idea-filter, m119-essential-questions, m119-grasps-task-designer, m119-misconception-as-path, m119-six-facets-audit, m119-whereto-planning |
| m120 | 《育儿脑科学：大脑发育的秘密与科学养育法》 池谷裕二 | m120-mechanism-translator, m120-nine-step-anxiety-loop, m120-predictive-engine, m120-process-feedback, m120-three-times-imprinting, m120-time-limited-patience, m120-variance-bandwidth |
| m121 | 《儿童的一百种语言》 洛利斯·马拉古齐（卡洛琳·爱德华兹、莱拉·甘第尼、乔治·福尔曼主编） | m121-child-image-first, m121-documentation-trace, m121-emergent-project, m121-following-leadership, m121-hundred-languages-lens, m121-listening-four-moves, m121-third-teacher-space |
| m122 | 《童年与社会》 爱利克·埃里克森 | m122-configuration-comparison, m122-crisis-reframe, m122-eight-stage-map, m122-history-relativity, m122-identity-seam, m122-read-situation-four-questions, m122-zone-mode-form |
| m123 | 《内在动机：自主掌控人生的力量》 爱德华·L.德西、理查德·弗拉斯特 | m123-aspiration-compass, m123-autonomy-support-five, m123-controlling-informational-reframe, m123-internalization-ladder, m123-motivation-nine-step, m123-soma-reward-test, m123-three-needs-audit |
| m124 | 《论教育之宗旨》 王国维 | m124-aesthetic-dual-role-guard, m124-complete-person-audit, m124-development-harmony-balance, m124-five-step-purpose-design, m124-framework-transplant-audit, m124-know-feel-will-diagnosis, m124-mindful-guard |
| m125 | 《蒙台梭利教学法》 玛丽亚·蒙台梭利 | m125-control-of-error, m125-environment-mismatch-diagnosis, m125-observation-first-loop, m125-prepared-environment, m125-sensitive-period-timing, m125-sensory-foundation-first, m125-teacher-withdrawal |
| m126 | 《培养人性》 玛莎·努斯鲍姆 | m126-argument-audit, m126-canonical-internal-critique, m126-capability-first-design, m126-concentric-circles, m126-narrative-imagination, m126-socratic-self-examination, m126-three-capabilities-audit |
| m127 | 《把整个心灵献给孩子》 瓦西里·苏霍姆林斯基 | m127-connect-before-correct, m127-five-education-lens, m127-joy-calibration, m127-living-knowledge, m127-self-esteem-guard, m127-study-the-child, m127-word-source-journey |
| m128 | 《孩子是个哲学家》 皮耶罗·费鲁奇 | m128-circle-time, m128-educator-quality-law, m128-mirror-moment, m128-mutual-becoming-archive, m128-privilege-reframe, m128-space-guard, m128-truth-mining |
| m129 | 《正面管教》 简·尼尔森 | m129-connect-before-correct, m129-democratic-meeting-ritual, m129-encouragement-not-praise, m129-kind-and-firm-matrix, m129-mistaken-goal-decoder, m129-repair-over-blame, m129-solution-focus-3r1h |
| m130 | 《学习如何学习》 约瑟夫·D·诺瓦克、D·鲍文·高文 | m130-cognitive-load-budget, m130-concept-map-five-steps, m130-gowin-vee-dissection, m130-metacognitive-revision, m130-teaching-learning-fallacy, m130-tool-lineage-audit, m130-understanding-as-structure |
| m131 | 《充实三元模型》 约瑟夫·伦祖利（Joseph S. Renzulli） | m131-consumer-producer-shift, m131-defensibility-case, m131-enrichment-triad-funnel, m131-flow-connection, m131-prototype-backward-design, m131-three-real-test, m131-three-ring-behavior |
| m132 | 《认知发展》 约翰·H·弗拉维尔、帕特丽夏·H·米勒 | m132-cognitive-diagnosis-loop, m132-constraints-three-factors, m132-developmental-locator, m132-indicator-audit, m132-metacognition-os, m132-paradigm-selector, m132-theory-change-lens |
| m133 | 《高等教育哲学》 约翰·S.布鲁贝克 | m133-academic-freedom-boundary, m133-common-base-point, m133-experience-over-logic, m133-five-step-legitimacy-loop, m133-limited-courage, m133-meaning-community-lens, m133-two-pole-map |
| m134 | 《一个称作学校的地方》 约翰·古德莱德 | m134-evaluation-depth-audit, m134-goal-focus-audit, m134-reform-root-audit, m134-sameness-alert, m134-simultaneous-renewal, m134-subject-integration-check, m134-talk-ratio-mirror |
| m135 | 《可见的学习》 约翰·哈蒂 | m135-comparison-baseline, m135-effect-size-lens, m135-evidence-four-questions, m135-feedback-triplet, m135-resource-priority, m135-visible-learning, m135-visible-teaching |
| m136 | 《人是如何学习的》 布兰斯福特、布朗、科金（主编） | m136-conditionalized-coding, m136-deep-knowledge-triad, m136-evidence-grading, m136-four-lens-design, m136-metacognition-loop, m136-prior-knowledge-diagnosis, m136-transfer-bridging |
| m137 | 《普通教育学》 约翰·弗里德里希·赫尔巴特 | m137-apperception-bridge, m137-deduction-chain-audit, m137-educative-teaching, m137-four-stage-cognition, m137-interest-diagnosis, m137-near-far-goals, m137-three-means-audit |
| m138 | 《认知负荷理论》 约翰·斯威勒（John Sweller）等 | m138-design-review-loop, m138-element-interactivity, m138-guided-inquiry-boundary, m138-presentation-integrity, m138-scaffolding-fading, m138-three-ledgers-audit, m138-worked-example-first |
| m139 | 《我们怎样思维》 约翰·杜威 | m139-attitude-skill-unity, m139-hypothesis-deduction, m139-inquiry-loop, m139-perplexity-first, m139-psychological-logical-bridge, m139-reflective-thinking-lens, m139-suspended-judgment |
| m140 | 《民主主义与教育》 约翰·杜威 | m140-anti-preparationism, m140-embryonic-society-design, m140-experience-loop, m140-experience-redesign-seven-step, m140-five-question-filter, m140-miseducation-alert, m140-theory-translation |
| m141 | 《经验与教育》 约翰·杜威 | m141-collateral-learning-audit, m141-either-or-diagnosis, m141-experience-knowledge-loop, m141-freedom-ladder, m141-growth-audit, m141-participation-order, m141-two-standard-filter |
| m142 | 《道德教育原理》 约翰·杜威 | m142-curriculum-social-index, m142-habit-interest-reason, m142-indirect-morality-guard, m142-method-as-ethics, m142-school-community, m142-two-ethics-paradox, m142-two-ideas-distinction |
| m143 | 《教育漫话》 约翰·洛克 | m143-autonomy-handover, m143-blank-slate-diagnosis, m143-four-tier-priority, m143-habit-opportunity-design, m143-honor-lever, m143-rule-minimization, m143-seven-step-loop |
| m144 | 《葛笃德如何教育她的子女》 约翰·海因里希·裴斯泰洛齐 | m144-element-reduction, m144-five-step-loop, m144-head-heart-hand-audit, m144-intuition-anchoring, m144-psychological-order, m144-ruins-test, m144-self-activity-first |
| m145 | 《情境认知与学习文化》 约翰·西里·布朗、阿兰·柯林斯、保罗·杜吉德 | m145-authenticity-audit, m145-cognitive-apprenticeship, m145-concept-as-tool, m145-culture-contrast, m145-indexicality-lens, m145-interdependent-triad, m145-tacit-expert-interview |
| m146 | 《依恋与丧失：依恋三部曲》 约翰·鲍尔比 | m146-base-four-questions, m146-defensive-process-lens, m146-internal-working-model, m146-mourning-sequence, m146-reading-detachment, m146-secure-base-lens, m146-three-conditions-separation |
| m147 | 《理解脑：新的学习科学的诞生》 经济合作与发展组织（OECD） | m147-blackbox-layering, m147-inquiry-five-step, m147-learning-ecology, m147-neuromyth-detection, m147-neuronal-recycling, m147-plasticity-window, m147-reversible-choice |
| m148 | 《超越智商：人类的智力三元论》 罗伯特·J.斯腾伯格（原著 Beyond IQ: A Triarchic Theory of Human Intelligence, 1985） | m148-competing-models, m148-component-diagnosis, m148-definition-reframe, m148-falsifiability-audit, m148-novelty-automatization, m148-tacit-knowledge-demo, m148-three-strategies |
| m149 | 《学习的条件和教学论》（1985年第四版；中文译本1999年）罗伯特·米尔斯·加涅 | m149-condition-matrix, m149-five-step-design, m149-learning-hierarchy, m149-nine-events-checklist, m149-outcome-classifier, m149-task-analysis, m149-transfer-test |
| m150 | 《教学设计原理》（第五版，2005年英文原著；2007年中文译本）Robert M. Gagné、Walter W. Wager、Katharine C. Golas、John M. Keller | m150-addie-loop, m150-five-outcomes, m150-formative-iteration, m150-media-fit, m150-nine-events-engine, m150-performance-objective, m150-prerequisite-tree |
| m151 | 《课程：基础、原理和问题》（中文第五版，2013；参照英文第七版，2016/2017）Allan C. Ornstein、Francis P. Hunkins | m151-assessment-alignment, m151-definition-spectrum, m151-design-six-elements, m151-development-orientations, m151-four-foundations-inquiry, m151-implementation-orientations, m151-seven-step-development |
| m152 | 《宝宝也是哲学家》（原著 *The Philosophical Baby*, 2009）Alison Gopnik | m152-exploration-exploitation-childhood, m152-five-step-gopnik-loop, m152-intervention-causal-probe, m152-lantern-spotlight-modes, m152-love-as-infrastructure, m152-possible-worlds-simulation, m152-theory-theory-lens |
| m153 | 《学习之道》（原著 *A Mind for Numbers*, 2014；中文译本2016）Barbara A. Oakley | m153-chunking, m153-dual-mode-switch, m153-illusion-of-competence, m153-memory-palace, m153-metaphor-hook, m153-procrastination-four-buttons, m153-sleep-consolidation |
| m154 | 《聪明教学7原理：基于学习科学的教学策略》（原著 *How Learning Works*, 2010；中文译本2012）Susan A. Ambrose等五位作者 | m154-development-climate-fit, m154-mastery-three-conditions, m154-motivation-three-plug, m154-prior-knowledge-probe, m154-self-regulated-handover, m154-structure-mapping, m154-targeted-practice-feedback |
| m155 | 《情境学习：合法的边缘性参与》（原著 *Situated Learning*, 1991；中文译本题名《情景学习》，2004）Jean Lave、Etienne Wenger | m155-apprenticeship-five-steps, m155-community-of-practice, m155-ethnographic-case-abstraction, m155-learning-curriculum, m155-legitimate-peripheral-participation, m155-participation-identity, m155-situated-learning-lens |
| m156 | 《课堂生活》（原著1968年初版、1990年修订版；中文译本2021）Philip W. Jackson | m156-classroom-observation-five-steps, m156-four-critical-lens, m156-hidden-curriculum-awareness, m156-power-attention-lens, m156-praise-economy, m156-three-feature-scan, m156-waiting-audit |
| m157 | 《头脑风暴：儿童、计算机与强大的观念》（原著 *Mindstorms*, 1980；第二版1993；2020修订重印）Seymour Papert | m157-body-syntonic, m157-debugging-culture, m157-gear-model, m157-inversion-principle, m157-microworld-design, m157-powerful-ideas-audit, m157-proteus-choice |
| m158 | 《爱弥儿》（原著 *Émile, ou De l'éducation*, 1762，法文五卷本）Jean-Jacques Rousseau | m158-capacity-desire-ratio, m158-consequence-feedback-loop, m158-negative-education, m158-pollution-source-diagnosis, m158-premise-audit, m158-three-educations-audit, m158-window-timing |
| m159 | 《儿童的语言和思维》（原著 *Le langage et la pensée chez l'enfant*, 1923；1948法文修订版；1959英文第三版）Jean Piaget | m159-clinical-probe, m159-decentering-drill, m159-monologue-respect, m159-nine-step-listening-loop, m159-retell-test, m159-speech-function-lens, m159-understanding-explanation-gap |
| m160 | *Genetic Epistemology*（1970，四场Woodbridge讲座；中文常译《发生认识论原理》）Jean Piaget | m160-conflict-design, m160-convergence-decision, m160-equilibration-engine, m160-five-step-genesis-loop, m160-genetic-audit, m160-knowledge-dichotomy, m160-operation-structure-audit, m160-schema-governance |
| m161 | 《教育科学与儿童心理学》（原著 *Psychologie et pédagogie*, 1969；英文译本1970）Jean Piaget | m161-action-symbol-ladder, m161-disequilibrium-engine, m161-four-factor-attribution, m161-image-vs-operation, m161-maturity-training-match, m161-reinvention-principle, m161-structure-diagnosis |
| m162 | *Cognition in Practice: Mind, Mathematics and Culture in Everyday Life*（1988）Jean Lave | m162-distributed-cognition, m162-dual-scenario-training, m162-equivalence-check, m162-participation-map, m162-problem-deconstruction, m162-situation-audit, m162-transfer-cooling |
| m163 | 《教育测量与评价》（原著 *Measurement and Evaluation in Teaching*, 1985年第五版）Norman E. Gronlund | m163-assessment-loop, m163-behavioral-objective, m163-blueprint-table, m163-dual-reference, m163-evaluation-formula, m163-item-type-match, m163-quality-triad |
| m164 | 《教育论》（原著 *Education: Intellectual, Moral, and Physical*, 1861，四篇论文汇编）Herbert Spencer | m164-activity-hierarchy, m164-candid-education, m164-curriculum-politics, m164-interest-principle, m164-natural-consequence, m164-recapitulation, m164-science-priority |
| m165 | 《意识形态与课程》 迈克尔·W.阿普尔 | m165-crack-resistance, m165-curriculum-genealogy, m165-hidden-curriculum-decode, m165-labeling-audit, m165-selective-tradition-lens, m165-steelman-counterexample, m165-technization-critique |
| m166 | 《为思维而教》 郅庭瑾 | m166-five-dimension-system, m166-knowledge-base-checkup, m166-nine-step-loop, m166-question-reframing, m166-teacher-first-self-check, m166-thinking-classroom-three, m166-thinking-ignition-point |
| m167 | 《教育的目的》 阿尔弗雷德·诺思·怀特海 | m167-few-but-deep, m167-freedom-discipline-calibration, m167-inert-ideas-audit, m167-interdisciplinary-integration, m167-living-ideas-link, m167-rhythm-three-stages, m167-style-audit |
| m168 | 《儿童心理之研究》 陈鹤琴 | m168-continuous-observation-diary, m168-developmental-sequence-mapping, m168-environment-enrichment, m168-intervention-revalidation-loop, m168-modeling-imitation-audit, m168-nine-window-observation, m168-theory-case-conclusion |
| m169 | 《生活即教育》 陶行知 | m169-good-life-standard, m169-learning-by-doing, m169-life-audit, m169-lifelong-education, m169-little-teacher, m169-proposition-inversion, m169-society-as-school |
| m170 | 《多元智能》 霍华德·加德纳 | m170-boundary-review, m170-concept-engineering, m170-criteria-sieve, m170-double-dissociation, m170-multi-entry-design, m170-profile-not-rank, m170-symbol-mediation |
| m171 | 《智能的结构》 霍华德·加德纳 | m171-combination-lens, m171-cultural-activation, m171-definition-reset, m171-eight-criteria-gate, m171-evidence-convergence, m171-multi-channel-design, m171-self-critique-chapter |
| m172 | 《艺术、心灵与大脑》 霍华德·加德纳 | m172-art-as-lab, m172-disciplined-intuition, m172-novel-appropriate-test, m172-symbol-system-analysis, m172-three-pillar-audit, m172-u-curve-observation, m172-zero-point-portfolio |
| m173 | 《艺术与人的发展》 霍华德·加德纳 | m173-cross-cultural-symbol-audit, m173-domain-transfer-test, m173-five-question-domain-loop, m173-orthogenetic-lens, m173-stage-mapping-audit, m173-symbol-system-lens, m173-three-domains-audit |
| m174 | 《艺术般的涂鸦》 霍华德·加德纳 | m174-artful-activity-lens, m174-double-immunity, m174-four-stage-observation, m174-oscillation-permission, m174-scribble-archive, m174-scribble-observation-loop, m174-syntax-before-semantics |
| m175 | 《教室里的哲学》 马修·李普曼 | m175-community-of-inquiry, m175-educational-novel, m175-p4c-nine-step-loop, m175-response-chain, m175-teacher-withdrawal, m175-thinking-teachability, m175-three-nature-checkup |
| m176 | 《教育中的思维》 马修·李普曼 | m176-curiosity-graveyard-audit, m176-judgment-tentative, m176-philosophy-concept-toolkit, m176-seven-failures-diagnosis, m176-six-misconceptions-purifier, m176-three-dim-nine-step-loop, m176-three-dimension-model |
| m177 | 《教学机智：教育智慧的意蕴》 马克斯·范梅南 | m177-anecdote-writing, m177-child-world-restraint, m177-dialogue-circle, m177-kairos-timing, m177-pedagogical-tact, m177-tact-seven-questions, m177-trust-audit |
| m178 | 《创造性思维》 马克斯·韦特海默 | m178-aha-incubation, m178-recentering, m178-reproductive-vs-productive, m178-restructuring-tutoring, m178-s1-s2-restructuring, m178-teach-structure-not-recipe, m178-three-principles |
| m179 | 《儿童哲学导论》 高振宇 | m179-confucian-inquiry-community, m179-critical-moment-timing, m179-dual-track-assessment, m179-local-stimuli-filter, m179-reconceptualization-third-way, m179-teacher-co-reflection, m179-three-questions-audit |
| m180 | 《孩子：挑战》 鲁道夫·德雷克斯 | m180-act-dont-talk, m180-encouragement-refill, m180-firm-not-harsh, m180-mind-your-own-business, m180-mistaken-goals-translator, m180-natural-logical-consequences |
| m181 | 《父母：挑战》 鲁道夫·德雷克斯 | m181-attribution-shift, m181-courage-model, m181-fear-inventory-audit, m181-indulgence-control-diagnosis, m181-parental-alliance, m181-projection-detector, m181-task-separation-home |
| m182 | 《学校在窗外》 黄武雄 | m182-clown-hat-detector, m182-experience-ladder-triangle, m182-knowledge-triage, m182-public-discourse-gate, m182-subject-experience-thinking, m182-three-interests-check, m182-two-tasks-audit |
| m183 | 《童年与解放》 黄武雄 | m183-dual-capacity-lens, m183-forest-before-trees, m183-liberation-audit, m183-nine-step-creative-loop, m183-tacit-guardian, m183-trial-error-reframe, m183-whole-utterance-trial |
| m184 | 《自我调节学习与学业成就：理论反思》 巴里·J.齐默尔曼、戴尔·H.申克 | m184-attribution-retrain, m184-choice-conditions, m184-how-shift-diagnosis, m184-self-efficacy-switch, m184-theory-comparison-matrix, m184-three-cycle-model, m184-volition-control |
| m185 | 《自我调节学习与表现手册》 巴里·J.齐默尔曼、戴尔·H.申克（主编） | m185-calibration-check, m185-definition-first-lens, m185-difference-parameter-audit, m185-four-part-reading, m185-handbook-five-steps, m185-measurement-scaling, m185-regulation-ecology-map |
| m186 | 《人类理解论》 约翰·洛克 | m186-innateness-premise-audit, m186-experience-source-trace, m186-idea-construction-map, m186-association-error-audit, m186-language-meaning-audit, m186-knowledge-boundary-map, m186-inquiry-improvement-loop |
