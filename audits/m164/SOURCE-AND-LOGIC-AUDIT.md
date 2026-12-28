# M164 原著来源与方法逻辑审计

## 一、书目身份与版本

目标作品：Herbert Spencer, *Education: Intellectual, Moral, and Physical*，1861年汇编出版。

本书由四篇此前分别发表的文章组成，汇编顺序并非按初刊时间排列：
1. “What Knowledge is of Most Worth?” — Westminster Review, July 1859.
2. “Intellectual Education” — North British Review, May 1854.
3. “Moral Education” — British Quarterly Review, April 1858.
4. “Physical Education” — British Quarterly Review, April 1859.

1861年原序署于London, May 1861。原序说明，汇编时对各篇作了修订，其中《智育》有重要增补，《体育》有少量修改。因此不能把四篇期刊初刊文本简单等同于1861年汇编本。

书目记录存在不同发行版与页数：
- London: Williams and Norgate, 1861, vi + 190 pp.
- New York: D. Appleton and Company, 1861, xv + 283 pp.
- 本仓库原Skill选择伦敦版作为书目基准；不同版次的页码不得混用。

## 二、原文数字文本可得范围

本轮取得的完整可读数字文本见Project Gutenberg的 *Essays on Education and Kindred Subjects*（Everyman's Library, 1911重印本）。该文本保留斯宾塞署于1861年5月的原序和四篇教育论文，另有Charles W. Eliot导论及其他文章。Google Books另列出Williams and Norgate 1861年、190页的伦敦版，并标为全文可读；本轮网页检索能确认该原版记录及其目录/部分页文，但没有把该Google Books全书逐页导出并与1911年重印本完成校勘。

使用边界：
- 本轮只把四篇教育论文作为M164正文范围。
- 1911年重印本可用于核验正文论证，但其页码不得冒充1861年伦敦版页码。
- 尚未逐页对照1861年伦敦版实物/扫描件，不能声称完成1861年版逐字校勘。
- 19世纪生理学、营养学、种族与性别判断须标记时代局限，不作为现代医学或教育科学结论。

## 三、七项原有Skill审查与修订

1. **life-activity-matrix**：原名activity-hierarchy把五类生活活动误写成严格等级。斯宾塞明确说，无需估计不同生活活动本身的重要性高低，因为科学被他视为对所有活动均有准备价值。改为“五类生活活动—知识需要矩阵”，分析知识对各类活动的贡献，不给活动本身机械排序。
2. **moral-consistency**：原slug candid-education与方法不符。原文“a candid medical man”出现在第一篇讨论猩红热、过度学习与父母健康知识的段落，不构成“坦率教育”概念。言行一致方法实际依据第三篇《道德教育》中对反复威胁、规则反复和不一致惩罚的批评。已更名并重写触发、步骤和边界。
3. **curriculum-politics**：保留为后续批判性审查工具；Apple 1979等理论属于后续参照，不能倒置为Spencer原文或声称由Apple单独创立课程政治学。
4. **interest-principle**：保留学习兴趣与愉悦作为教学检验，但不将其简化为“只教有趣内容”。斯宾塞承认复杂能力的训练有时需要间接动机；必要练习不应被取消。
5. **natural-consequence**：明确区分自然后果与成人任意惩罚，加入安全、公平、比例、可理解性和成人必要干预。原著明确承认幼儿接触剃刀等严重风险时必须立即制止。
6. **recapitulation**：斯宾塞在《智育》中把知识历史发生顺序与个体学习顺序相协调的主张归于孔德（Comte），不能直接等同于海克尔后来的生物发生律。将“由简入繁、由具体到抽象”等教学原则与历史重演假设拆开，要求分别检验。
7. **science-priority**：保留科学优先论作为斯宾塞的历史性主张；区分作者结论与当代课程综合判断，不能把“科学居首、人文有位”说成斯宾塞原文结论。

## 四、补齐原著第四篇《体育》

原有七项Skill缺少对第四篇《体育》的直接方法提炼。根据正文关于身体成长、营养、衣着、运动、自由游戏、过度学习与休息的讨论，新增：
- **physical-development-balance**：审查学习负荷是否挤占身体成长、运动、休息和恢复条件；不提供诊断或医学处方。
- **natural-play**：保留多样、自主、安全的身体游戏机会；正式操练可以补充，不应被误作自由游戏的完全替代。

新增两项的现代安全边界和可及性规则属于本Skill应用建模，不是Spencer原文中的标准化工具。


## 六、可追溯来源

- Wellcome Collection，London: Williams and Norgate, [1861?]，vi + 190页，标注“stereotyped—third thousand”：https://wellcomecollection.org/works/sehnca5h
- Google Books，Williams and Norgate, 1861，190页，目录列出四篇正文并提供全文版入口：https://books.google.com/books?id=-x0CAAAAQAAJ
- Project Gutenberg，*Essays on Education and Kindred Subjects*，1911重印本，包含Spencer 1861年5月原序及四篇教育论文：https://www.gutenberg.org/ebooks/16510
- Open Library，New York: D. Appleton and Company, 1861，283页的美国版记录：https://openlibrary.org/books/OL23339067M/Education_intellectual_moral_and_physical

## 七、结论

M164形成九项可按需调用的Skill，覆盖四篇教育论文的主要方法主题。V2桌面情境测试、V3边界反例测试、九项Skill交叉调用和触发识别测试均已完成，相关记录已写入仓库。当前可标记为“书目身份与可读文本见证核验完成；九项Skill桌面逻辑审计通过”。尚未完成1861年伦敦版逐页对照校勘、真实课堂效果验证及现代医学主张验证。
