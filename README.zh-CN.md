# AI 会议论文写作指南

[![许可证：MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · 简体中文

中文指南 · **[AI 科研 skills](AutoResearch.zh-CN.md)**

从研读文献到投稿回复，按研究阶段介绍 17 个 Skill 的用途、所需材料和判断依据。

**[阅读英文原版手册](Handbook.md)** · 作者：[hzwer](https://github.com/hzwer)、[DingXiaoH](https://github.com/DingXiaoH) · [AI 科研与写作 Skills](#ai-科研与写作-skills) · [常见实验误区](NotGoodIdeas.md)

> 比起性能提升，更重要的是发现新现象、分享新想法。
>
> —— [手册：提炼核心想法](Handbook.md#find-the-core-idea)

AutoResearch 系统可以告诉你哪次实验的分数最高。**如果明天就有人刷掉了这个分数，读者还能从你的论文里学到什么？**

[写作手册](Handbook.md)讨论了如何提炼一项工作的贡献、组织论证，让读者看懂你的发现。下面的 Skill 把这些问题提前到选题和实验阶段，供大家给自己的 AutoResearch 系统查漏补缺。

## 抽到一个好结果，只是有了条研究线索

尝试的方案越多，越容易碰巧得到一个看起来很有说服力的结果。即使涨点纯属随机波动，AI 也能给表现最好的方案写出一套听起来很合理的解释。

在给一项工作署名之前，至少要能用自己的话回答三个问题：

- **为什么这个指标有价值？** 指标提高了，会改变谁的做法，或者改变我们对这个问题的什么认识？
- **最相关的几篇论文究竟证明了什么？** 它们的结论依赖哪些前提？哪些对照实验让你信服？
- **如果 AI 错了，你怎么知道？** 能否用没有参与方案筛选的独立证据，设计一项有可能推翻当前结论的验证？

如果暂时答不上来，先读原论文、检查代码、复现关键对照。解释写得流畅与否，不能用来判断它的真假。

## 下一轮实验前，先试试这样问

把 [Experiment Design · 实验设计](skills-CN/experiment-design.md) 的指令、训练曲线和实验配置交给 Agent：

> 在当前训练预算下，我们的方法领先。它是用更少的计算量达到了同样的效果，还是在更大的训练预算下依然有优势？先看看已有的 checkpoint 能回答哪些问题。预算只够再跑一次，只有当结果可能改变论文结论时，才建议追加实验。

再对照手册里[关于论证严谨性的讨论](Handbook.md#consider-defensibility)，检查 Agent 的回答。如果论文打算说「收敛更快」，读者能否看出比较时**固定的是什么**：训练步数、token 数、计算量，还是实际耗时？

## AI 科研与写作 Skills

以下 17 个 Skill 都是独立的 Markdown 文件，点击表中的标题即可阅读[简体中文译版](skills-CN/)，也可以对照[英文原版](skills/)。无论是准备组会、评审论文，还是完善已有的 AutoResearch 流程，都可以按需选用。

**按你要做的判断来选，不必按顺序执行。**

- **读论文：** Paper Reading 讲清楚原文的发现；Research Insight 判断哪些东西值得迁移到自己的工作中。
- **选方向：** Research Taste 比较研究问题，Novelty Check 查先例。准备立项时用 Research Idea Review，有了初步结果、考虑追加投入时用 Early Stopping。
- **做实验：** Research Discovery 从历史记录里提炼候选现象和一条预测；需要具体配置、对照和预算时用 Experiment Design。
- **审结果：** 数字怎么来的，查 Experiment Audit；数字支持哪句话，查 Claim–Evidence Check；整篇贡献是否成立，看 AI Paper Review；引文是否支持原句，看 Citation Check。

### 研读论文与提炼研究启发

| Skill | 适用场景 | 希望回答的问题 |
| --- | --- | --- |
| [Paper Reading · 论文研读](skills-CN/paper-reading.md) | 理解论文的核心思路和技术细节 | 哪一步最关键？如何解读决定性证据？哪些解释超出了证据范围？ |
| [Research Insight · 研究启发](skills-CN/research-insight.md) | 决定是否跟进已有工作 | 今天还有什么值得借鉴？迁移时哪个假设最可能失效？ |
| [Novelty Check · 研究查新](skills-CN/novelty-check.md) | 判断一项贡献是否已有先例 | 换一套术语，前人是否已做过？与最接近的工作相比还剩什么增量？ |

### 选题与实验

| Skill | 提供给 Agent 的材料 | 希望回答的问题 |
| --- | --- | --- |
| [Research Taste · 发现问题](skills-CN/research-taste.md) | 反常现象、失败记录、不同解释 | 哪个现象最值得发展成研究问题？ |
| [Research Idea Review · 选题评审](skills-CN/research-idea-review.md) | 研究方案、最接近的已有工作、资源限制 | 这项增量值得现在投入试验吗？最关键的前提是什么？ |
| [Rough First Draft · 研究初稿](skills-CN/rough-first-draft.md) | 研究笔记、计划中的对照、已有结果 | 先写一版短稿。即使实验全部符合预期，哪些结论仍然站不住脚？ |
| [Experiment Design · 实验设计](skills-CN/experiment-design.md) | 候选假设、可用的 checkpoint、预算 | 哪组对照能以最低成本区分几种解释？ |
| [Experiment Audit · 实验核查](skills-CN/experiment-audit.md) | 报告数值、运行编号、代码、数据划分、日志 | 能否从表格里的数字追溯到实际执行的评测？ |
| [Research Discovery · 发现新现象](skills-CN/research-discovery.md) | 包含失败和淘汰方案的实验记录 | 排名掩盖了什么现象？据此对新数据做一条可以验证的预测。 |
| [Claim–Evidence Check · 证据核查](skills-CN/claim-evidence-check.md) | 论文主张、图表、实验设置、方案筛选记录 | 每条主张对应什么证据？现有结果最多能支持什么说法？ |
| [Early Stopping · 研究止损](skills-CN/early-stopping.md) | 最初目标、历次尝试、剩余资源 | 同样的预算，继续做下一组实验，还是投入其他方向更值得？ |

### 写作、审稿与投稿

| Skill | 可以直接交给 Agent 的任务 | 手册相关章节 |
| --- | --- | --- |
| [AI Paper Review · 论文评审](skills-CN/ai-paper-review.md) | 主要贡献是否成立？给出定性判断、决定性理由和最有力的反方意见。 | [缩短读者困惑的时间](Handbook.md#shorten-confusion-time) |
| [Citation Check · 引用核查](skills-CN/citation-check.md) | 核对文献信息，并确认被引版本是否支持引用它的那句话。 | [描述相关工作](Handbook.md#describe-the-related-work) |
| [Reduce AI Tone · 减少 AI 腔](skills-CN/reduce-ai-tone.md) | 标出删掉也不损失信息的句子，保留作者的语气和必要的技术限定。 | [加强论证逻辑](Handbook.md#enhance-logical-strength) |
| [Paper Compression · 压缩篇幅](skills-CN/paper-compression.md) | 在篇幅限制内保留关键对照、前提和例外。 | [提高信息密度](Handbook.md#increase-information-density) |
| [Deadline Check · 投稿前检查](skills-CN/deadline-check.md) | 按今年的会议要求核对最终 PDF 和投稿信息，列出尚未核实的事项。 | [截稿前几小时的检查清单](Handbook.md#checklist-for-the-last-few-hours) |
| [Rebuttal · 回复审稿意见](skills-CN/rebuttal.md) | 哪些质疑会动摇主要结论？在规定篇幅内起草回复。 | [常见负面审稿意见](Handbook.md#common-negative-review-comments) |

## 如何使用

材料不足时，先在授权范围内查找相关记录。能判断的部分先给结论，其余标为未核实。只有答案会改变判断时才追问。无人值守时，列出条件和待确认项，不停下来等回复。缺少材料不代表可以扩大访问范围或对外发送未公开内容。

- **接入已有的 AutoResearch 系统：** 在相应阶段加载 Skill 和已有材料。例如，第一版实验表格出来后、起草摘要之前，用 Claim–Evidence Check 核查结论。
- **直接在对话中使用：** 粘贴 Skill 的指令和研究材料，说明你需要做什么决定。
- **使用支持 `SKILL.md` 的 Agent：** 将整个文件连同开头的名称和描述保存到 `<技能目录>/<技能名>/SKILL.md`。例如，将 `skills-CN/research-taste.md` 保存为 `<技能目录>/research-taste/SKILL.md`。中英文版的技能名相同，安装时二选一即可。

向 AI 提供稿件、审稿意见和实验记录前，请先确认保密要求和会议政策允许这样使用。

## 许可证

本仓库的全部内容，包括手册、文章和 Skills，均采用 [MIT 许可证](LICENSE)。
