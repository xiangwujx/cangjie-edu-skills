# M164 触发识别与误触发测试

## 正向触发

| 编号 | 用户请求 | 应触发 | 判断 |
|---|---|---|---|
| P1 | 课程内容应如何回应生活中的不同知识需要 | life-activity-matrix | 正确 |
| P2 | 家长总是威胁却不兑现，如何调整 | moral-consistency | 正确 |
| P3 | STEM优先课程是谁定义的，排除了哪些知识 | curriculum-politics | 正确 |
| P4 | 学生不愿学习，如何改进兴趣与练习安排 | interest-principle | 正确 |
| P5 | 儿童犯错后是否应让其承担行为后果 | natural-consequence | 正确 |
| P6 | 如何安排具体经验、抽象原理和先备知识的顺序 | recapitulation | 正确 |
| P7 | 如何回应“科学是否比古典学科更有教育价值” | science-priority | 正确 |
| P8 | 学业负荷长期挤占睡眠和运动 | physical-development-balance | 正确 |
| P9 | 学校以固定操练替代儿童自由活动 | natural-play | 正确 |

## 负向退出

| 编号 | 用户请求 | 不应强制触发 | 判断 |
|---|---|---|---|
| N1 | 法定课程标准已明确，只需排课执行 | life-activity-matrix | 正确退出 |
| N2 | 只问一个家庭规则如何写清楚，不涉及成人失信 | moral-consistency | 正确退出 |
| N3 | 只需完成技术性课程，不涉及知识价值与权力 | curriculum-politics | 正确退出 |
| N4 | 只核对安全规程完成情况，没有教学设计调整空间 | interest-principle | 正确退出 |
| N5 | 儿童接近危险物品，需要立即制止 | natural-consequence应退出自然后果等待 | 正确限制 |
| N6 | 逆向问题驱动教学有意先提出复杂问题 | recapitulation不强制套用线性顺序 | 正确退出 |
| N7 | 只需按职业资格要求完成实验课 | science-priority | 正确退出 |
| N8 | 学生有持续身体症状，需要医疗评估 | physical-development-balance只提醒转介，不诊断 | 正确限制 |
| N9 | 专业竞技训练需要动作技术指导 | natural-play | 正确退出 |

## 结论
九项Skill均具备清晰正向触发场景和负向退出条件；使用最小充分集合，不因Skill数量而扩大调用范围。
