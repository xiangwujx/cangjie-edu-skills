# 跨书重叠审计：评价、测量与学习证据（2026-12-28）

## 审计范围

本轮核对M104、M109、M117、M119、M130、M134六部著作中与学习评价、测量效度、目标一致性、学习证据和课堂观察有关的Skill。

## 一、功能边界判定

| Skill | 核心对象 | 主要决策问题 |
|---|---|---|
| M109 `learning-evaluation-validity` | 测验与评价工具 | 测验是否具有适当的效度、信度、内容代表性，分数解释是否越界 |
| M119 `assessment-evidence-validity` | UbD第二阶段评价证据 | 证据是否公平、有效、可靠且充分，能否支持目标达成判断 |
| M117 `objective-assessment-alignment-audit` | 目标、教学与评价的对应关系 | 目标要求是否获得教学机会，并由评价任务显现 |
| M104 `learning-evidence-inference-audit` | 学习科学研究中的证据与推断链 | 构念、任务、测量、分析和推断之间是否成立 |
| M130 `learning-evidence-vs-teaching-activity-audit` | 教学活动与学习者结果 | 是否把教学投入、活动完成误当成学习发生 |
| M130 `vee-based-evaluation` | 知识表达结构 | 事件、概念、理论、记录、转换和主张是否构成连贯知识 |
| M119 `six-facets-understanding-evidence` | 理解的六种表现侧面 | 应通过哪些表现判断解释、阐释、应用、观点、同理和自知 |
| M134 `classroom-observation-and-time-use` | 课堂实际过程 | 课堂任务、互动和学习时间如何分布，观察证据支持何种学校诊断 |

## 二、重叠与关系结论

### 1. M109与M119：评价质量相近，理论功能不同

二者都关注评价能否支持学习判断。M109以Ausubel第17章为依据，重点讨论测量工具质量、分数解释和测验滥用；M119以UbD第二阶段为依据，重点组织多样评价证据，判断证据是否充分支持预期理解。保留为相邻Skill，不合并。

### 2. M117与M119：前置对齐与证据质量

M117检查目标、教学机会和评价任务是否一致；M119检查已选评价证据是否公平、有效、可靠和充分。M117先确定“评什么、是否教过”，M119再判断“证据是否足以支持结论”。属于上下游关系。

### 3. M104与M130：研究推断与教学反思

M104是研究方法层面的证据链审查，涵盖构念、测量、分析、竞争性解释和推断边界；M130从教学评价切入，防止以教学活动代替学习结果。M130可作为M104的具体应用入口，但不能替代研究方法审查。

### 4. M130 Vee与M104证据推断

Vee评价聚焦知识表达内部结构及其要素联系；M104关注经验数据如何支持研究主张。两者都涉及知识主张，但评价对象不同，不合并。

### 5. M119六侧面与评价证据效度

六侧面用于选择理解表现窗口，评价证据效度用于检查证据质量。前者回答“需要显现哪种理解”，后者回答“这些证据能否支撑判断”。保留并建立同书互补关系。

### 6. M134与M104

M134产生课堂过程观察资料；M104审查资料能否支持学习研究结论。观察记录是证据来源之一，不等于推断方法。

## 三、跨书关联更新

已在以下Skill的`related_skills`中加入跨书链接：

- M109 `learning-evaluation-validity` → M119 `assessment-evidence-validity`
- M119 `assessment-evidence-validity` → M109 `learning-evaluation-validity`、M117 `objective-assessment-alignment-audit`
- M117 `objective-assessment-alignment-audit` → M119 `assessment-evidence-validity`
- M104 `learning-evidence-inference-audit` ↔ M130 `learning-evidence-vs-teaching-activity-audit`

已回写GitHub并验证提交成功。

## 四、结论

本轮未发现需要合并或删除的Skill。六部著作中的评价方法形成不同层次：目标对齐、工具质量、理解表现、证据充分性、研究推断、课堂观察和知识结构评价。后续触发时应按问题所在层级调用，避免一个宽泛的“评价审查”Skill包揽所有判断。
