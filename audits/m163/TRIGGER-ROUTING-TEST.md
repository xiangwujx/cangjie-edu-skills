# M163 触发识别与误触发测试

## 正向触发

| 编号 | 用户请求 | 应触发 | 判断 |
|---|---|---|---|
| P1 | 把“理解生态系统”改写成可观察但不琐碎的学习结果 | behavioral-objective | 正确 |
| P2 | 规划一份覆盖六个单元的期末测验 | blueprint-table | 正确 |
| P3 | 判断解释性推理该用选择题、短答还是实作 | item-type-match | 正确 |
| P4 | 检查自编测验的信度、效度证据和题目表现 | quality-triad | 正确 |
| P5 | 同时解释学生百分等级和课程掌握程度 | dual-reference | 正确 |
| P6 | 评价报告中区分测量数据、课堂观察和价值判断 | evaluation-formula | 正确 |
| P7 | 从目标、命题、施测到反馈审计整个考核流程 | assessment-loop | 正确 |

## 负向退出

| 编号 | 用户请求 | 不应强制触发 | 判断 |
|---|---|---|---|
| N1 | 查一个学生本次测验原始分数 | assessment-loop / quality-triad | 正确退出 |
| N2 | 临时编一道低风险口头检查题 | blueprint-table / assessment-loop | 正确退出 |
| N3 | 设计完全开放的艺术创作活动，不做预先评分 | behavioral-objective | 正确退出或仅澄清评价方向 |
| N4 | 已确定评价证据，只问如何写清楚作品反馈 | dual-reference / blueprint-table | 正确退出 |
| N5 | 只有一个小班的少量答卷，要求判断信度 | quality-triad应触发边界提醒，不得产出虚假稳定系数 | 正确限制 |
| N6 | 法规已规定固定合规标准，只需核对是否满足 | dual-reference不重新设定法定标准 | 正确退出 |
| N7 | 只讨论课程目标的教育价值，不涉及评价和测量 | quality-triad / item-type-match | 正确退出 |

## 结论
七项Skill均有合理正向触发场景；负向测试显示应采用最小充分调用，不为展示技能数量而强制启动所有工具。
