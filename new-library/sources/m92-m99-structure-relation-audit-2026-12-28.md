# M92—M99结构与关联复核记录（2026-12-28）

## 一、范围与验收标准

范围：M92—M99八本书目目录。

- 实际Skill文件：37项（M92 2、M93 2、M94 0、M95 11、M96 0、M97 7、M98 8、M99 7）。
- M94、M96没有建立新Skill，是依据正文不可得和证据不足作出的有意结项决定；不将零文件误判为文件缺失。
- 检查R/I/A1/A2/E/B、来源元数据、claim_status、quality_checks、职责交接和交叉审计。
- 验收只针对结构、元数据、职责与关联，不提升原著正文覆盖状态。

## 二、逐书结果

| 书目 | Skill文件数 | 交叉审计 | 结构结果 | 当前来源状态 |
|---|---:|---|---|---|
| M92 Stixrud & Johnson, *The Self-Driven Child* | 2 | 有 | 2/2通过 | partial_text |
| M93 Pinar, *Autobiography, Politics, and Sexuality* | 2 | 有 | 2/2通过 | partial_text |
| M94 Pinar et al., *Understanding Curriculum* | 0 | 仅旧Skill归属审计 | 无新Skill待验 | bibliographic_and_partial_toc |
| M95 NRC, *How People Learn: Expanded Edition* | 11 | 有 | 11/11通过 | partial_text |
| M96 Kronman, *Education's End* | 0 | 仅旧Skill归属审计 | 无新Skill待验 | bibliographic_and_partial_toc |
| M97 Ericsson & Pool, *Peak* | 7 | 有 | 7/7通过 | partial_text（底层研究文本可得；2016年书本身仅核书目/目录） |
| M98 Giordan, *Apprendre!* | 8 | 有 | 8/8通过 | partial_text（作者一手论文可得；1998年书本身未连续读取） |
| M99 Doll, *A Post-Modern Perspective on Curriculum* | 7 | 有 | 7/7通过 | bibliographic_and_secondary_excerpt_only |
| **合计** | **37** | **8/8书目均有关系审查材料** | **37/37通过** | 来源限制分别保留 |

## 三、本轮修复

本轮修订30项Skill文件，并为M99新建缺失的书目README。

### M92（2项）
- 两项均补入claim_status与quality_checks。
- N.U.T.S.框架明确归于Sonia Lupien，不归Stixrud/Johnson原创；压力与控制感Skill保留成人安全责任边界。

### M93（2项）
- 两项均补入claim_status与quality_checks。
- currere补入1975年原始论文的文章级来源锚点；reconceptualization补入1978年原始论文的文章级来源锚点。
- 保留四阶段可调整、回溯阶段先观察后解释，以及reconceptualization并非单一操作程序的边界。

### M94（0项）
- 未建立新Skill。现有证据仅到书目、目录和摘要；三项候选待正文，其他旧工具迁移或共享化。
- 不按旧版七项数量强行创建Skill。

### M95（11项）
- 11项全部补入claim_status与quality_checks。
- 综合协调器补入第1–11章跨章节来源锚点，并明确为本库综合，不是NRC委员会提出的统一模型。
- 自检条件分别覆盖专家知识组织、条件化知识、先前知识、元认知、迁移、四种学习环境视角、PCK、教师共同体、技术支持、研究—实践双向桥接及综合调度。

### M96（0项）
- 未建立新Skill。原书正文未取得；三项候选待正文，其余旧工具明确为共享工具或本库个人反思工具。
- 不把目录和出版社简介扩写为作者方法。

### M97（7项）
- 七项全部补入claim_status、source_chapters及quality_checks。
- 章节锚点明确区分2016年《Peak》目录与1993/2006年底层原始研究；2016年书本身未取得连续正文，不宣称已逐章核验。
- 保留10,000小时并非普遍门槛、遗传因素并非完全无关、每日4–5小时并非普遍训练处方等边界。

### M98（8项）
- 八项统一claim_status的原著明示/文本概括/操作化分层，并补入文章级source_chapters锚点。
- 七项以Giordan作者一手理论论文为核心依据；questioning-culture-development没有章节级原文锚点，明确标记仅有出版社简介与目录支持，继续保持provisional_source_limited。
- 原著1998年《Apprendre!》连续正文未取得，不把作者另一篇独立论文冒充该书正文。

### M99（7项）
- 七项均已具备六段结构、来源边界、claim_status、quality_checks和关联引用；全部保持provisional_source_limited。
- 新建此前缺失的`new-library/skills/m99/README.md`，列明七项清单、来源限制、旧候选处置和审计链接。
- 4R作为课程标准，不写成作者四步程序；self-organization-boundary继续标记为本库跨章节综合；Tyler原文、Doll批评与本库映射分层。

## 四、关联与职责边界

- **M92**：NUTS压力源识别处理事件特征；压力与控制感分析处理儿童主观控制感和授权边界。两者互补，不互相替代。
- **M93**：currere处理个体教育经验的时间结构；reconceptualization分析课程研究领域的范式和方法变化，层级不同。
- **M94**：currere方法已在M93依据1975年原始论文重建，不在M94重复建档；横向话语定位与纵向领域史候选分开保留待核。
- **M95**：知识组织、适用条件、先前知识、元认知、迁移、环境架构、学科教学知识、教师学习、技术、研究实践桥接和综合协调器各有独立输入输出；协调器只调度，不替代专项Skill。
- **M96**：公共叙事审查、个人意义反思、阅读对话候选分别处理；没有连续正文，不建立作者方法Skill。
- **M97**：刻意练习设计、常规练习诊断、心理表征、平台期再训练、挑战边界、天赋证据审查和负荷恢复分别处理训练设计、诊断、认知机制、难度、归因和恢复；stretch-zone功能已并入挑战边界校准。
- **M98**：变构模型解释学习机制；概念系统诊断识别学习者当前结构；失衡设计、意义生成、知识动员、教学环境、认识反思和组织质疑文化分别处理不同层级。
- **M99**：4R总审查调用Richness、Recursion、Relations、Rigor专项工具；自组织边界与Tyler比较工具各有独立用途。七项均来源受限，不能据内部逻辑验收升级为原著内容级accepted。

未发现本组必须合并的完全重复Skill。M94/M96不创建Skill、M98/M99保留来源受限状态，均属于有证据边界的明确结项，而非漏做。

## 五、最终结论

**M92—M99共37项现有Skill的结构与关联检查通过。** 本轮修复30项Skill文件的元数据/质量清单缺口，补齐M99 README；M94和M96继续保持零新Skill的审慎结项。

来源覆盖等级不变。内部逻辑通过不代表目标原著全文已读或真实教学场景验证完成。
