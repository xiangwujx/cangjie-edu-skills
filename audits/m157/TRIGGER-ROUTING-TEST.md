# M157 七项Skill触发路由测试

日期：2026-12-28  
类型：描述与A2触发边界桌面检查

| 用户任务 | 主触发Skill | 可选协同Skill | 不应误触发 |
|---|---|---|---|
| 用身体转身理解海龟旋转与转向 | body-syntonic | microworld-design | gear-model（除非还需寻找个体兴趣对象） |
| 学习者害怕数学，想从其兴趣对象找到理解入口 | gear-model | body-syntonic | debugging-culture（除非存在可诊断的具体错误） |
| 让孩子编写程序控制计算机，而非只接受机器操练 | inversion-principle | proteus-choice | powerful-ideas-audit（除非还要审查观念内容） |
| 判断学校采购的平台会成为电子课本还是建构工具 | proteus-choice | inversion-principle、powerful-ideas-audit | body-syntonic（除非需要具身界面设计） |
| 设计可探索规则的LOGO/物理学习环境 | microworld-design | body-syntonic、debugging-culture | gear-model（除非个体模型是核心需求） |
| 程序运行结果不符合预期，如何定位与修复 | debugging-culture | inversion-principle | powerful-ideas-audit（除非任务同时要求课程/产品价值审计） |
| 评估编程产品究竟携带哪些可理解的重要观念 | powerful-ideas-audit | microworld-design、proteus-choice | debugging-culture（除非聚焦错误处理机制） |

## 重点边界

- “讲出来才算懂”不能单独触发inversion-principle；优先判断是否需要将想法外化为可执行程序、规则或作品。费曼式口头输出只是相邻方法。
- “具身学习”是宽泛领域词；只有目标概念与身体动作/空间经验存在可靠结构对应时，才触发body-syntonic。
- “犯错”不自动触发debugging-culture；必须存在可观察、可定位、可修复并能安全复测的对象。
- “有趣的沙盒”不自动构成microworld；需要环境承载可探索的重要观念。
- “有编程”不自动意味着强大观念可及；powerful-ideas-audit必须追问概念内容和学习证据。

**判定：**七项Skill的触发对象可区分；body-syntonic/gear-model、microworld/powerful-ideas、inversion/Proteus等相邻关系需要保留协同调用，不应强行互斥。
