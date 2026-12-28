# M167 触发识别与误触发测试

## 正向触发

| 编号 | 用户请求 | 应触发 | 判断 |
|---|---|---|---|
| P1 | 课程内容太多，学生只记住零碎事实 | few-but-deep | 正确 |
| P2 | 学生有兴趣但缺少基本方法，或反之 | freedom-discipline-calibration | 正确 |
| P3 | 学生能背概念却不会用、检验或联系其他知识 | inert-ideas-audit | 正确 |
| P4 | 设计真实问题驱动的跨学科课程 | interdisciplinary-integration | 正确 |
| P5 | 知识已学会但未进入真实经验和新组合 | living-ideas-link | 正确 |
| P6 | 学习过程在探索、精确训练和综合应用之间失衡 | rhythm-three-stages | 正确 |
| P7 | 方案正确但表达冗长、笨拙或浪费 | style-audit | 正确 |

## 负向退出

| 编号 | 用户请求 | 不应强制触发 | 判断 |
|---|---|---|---|
| N1 | 课程标准要求保留的基础内容 | few-but-deep不得机械删减 | 正确限制 |
| N2 | 高风险安全任务需遵守强制规范 | freedom-discipline不得以自由取代底线 | 正确限制 |
| N3 | 单次记忆任务只需准确记忆 | inert-ideas不立即判为惰性 | 正确限制 |
| N4 | 主题本身不需要跨学科 | interdisciplinary-integration | 正确退出 |
| N5 | 观念尚未掌握或来源不可靠 | living-ideas-link先不激活 | 正确退出 |
| N6 | 单次应急任务只需告知结论 | rhythm-three-stages | 正确退出 |
| N7 | 内容事实或逻辑尚未正确 | style-audit | 正确退出 |

## 结论
七项Skill均有正向触发场景和负向退出条件；不为展示Skill数量而强制调用。
