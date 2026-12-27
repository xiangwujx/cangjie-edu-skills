# m92两项Skill交叉审计（2026-12-27）

## 审计范围

两项Skill以2018年Viking版官方书目、Penguin Random House官方样章第1章正文为依据进行内部逻辑审查。其他章节连续正文未读取。

## 一、独立功能判定

| Skill | 核心问题 | 输入 | 产出 | 边界 |
|---|---|---|---|---|
| nuts-stressor-assessment | 具体情境包含哪些压力源特征 | 事件、新奇性、不可预测性、自我威胁、控制感 | NUTS因素表与压力源结构图 | 识别压力源，不判断授权边界 |
| stress-control-analysis | 儿童是否有适当的理解、选择和影响结果的控制感 | 儿童能力、事件风险、选择空间、成人责任 | 控制边界表与动态授权方案 | 分析控制感，不替代NUTS分类 |

两项功能不同，保留为独立Skill。

## 二、旧七项处理

1. stress-control-lens：重建为stress-control-analysis。
2. nuts-stressors：重建为nuts-stressor-assessment；纠正章节归属，NUTS归于Sonia Lupien。
3. consultant-parent：出版社简介支持总体方向，但本轮未读取连续正文，保留候选。
4. decision-boundary：缺少原文细节，保留候选，不验收三级决策流程。
5. downtime-recovery：缺少对应章节正文，保留候选。
6. intrinsic-motivation-three：自主、胜任、关系联结归于Deci/Ryan自我决定理论，不归作者原创。
7. non-anxious-presence：与Bowen家庭系统理论传统相关，本轮未核到本书原文锚点，迁移/降级。

## 三、来源边界

- NUTS = Novelty、Unpredictability、Threat to the ego、Sense of low control；Stixrud/Johnson在书中引用并应用，非原创提出。
- NUTS不是临床诊断量表。
- 低控制感是压力源之一，但适当控制感不等于孩子决定所有事项。
- 家长顾问、休息恢复和决策边界需等相关章节原文可得后再独立建Skill。

## 四、结论

两项Skill输入、判断对象和产出不同，内部逻辑通过。其他五项候选保留待核或按理论真实来源迁移，不凭出版社简介扩写流程。

验收范围：internal_coherence_only。
source_coverage：bibliographic_and_partial_text（官方样章第1章部分正文）。
