# AutoResearch 与论文写作 Skills

[English](README.md) · 简体中文 · [浏览全部 17 个 Skills](#ai-科研与写作-skills) · [如何使用](#如何使用) · [原版写作手册](Handbook.md)

**17 个独立的 Markdown 技能**，提供[中文版](skills-CN/)和[英文版](skills/)。可以接入 AutoResearch 流程，帮 Agent 判断下一轮实验做什么；也可以直接用于论文写作，核查论据、精简表达、回复审稿意见。

![科研与写作流程：读文献、提问题、做实验、核查结果、写作、投稿。](WritingAIPaper.svg)

## AutoResearch：下一轮实验做什么？

一轮扫参结束后，把包括失败尝试在内的完整记录交给 Agent。先用[发现新现象](skills-CN/research-discovery.md)找出一条被排名掩盖的规律，提出可验证的预测。再用[研究止损](skills-CN/early-stopping.md)判断这条预测值不值得再花一次实验预算。

如果值得，就把训练曲线和配置交给[实验设计](skills-CN/experiment-design.md)。例如：

> 在当前训练预算下，我们的方法领先。它是用更少的计算量达到了同样的效果，还是在更大的训练预算下依然有优势？先看看已有的 checkpoint 能回答哪些问题。预算只够再跑一次，只有当结果可能改变论文结论时，才建议追加实验。

看回答时，检查两点：比较时**固定的是什么**（训练步数、token 数、计算量，还是实际耗时）？不同结果分别会怎样改变论文结论？

## AI 科研与写作 Skills

按你现在要做的判断来选，每个技能都能单独使用。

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

## 延伸阅读

- [AI 会议论文写作指南（英文原版）](Handbook.md)，作者：[hzwer](https://github.com/hzwer)、[DingXiaoH](https://github.com/DingXiaoH)
- [常见实验误区](NotGoodIdeas.md)
- [中文指南：AI 科研 skills](AutoResearch.zh-CN.md)

## 许可证

本仓库的全部内容，包括手册、文章和 Skills，均采用 [MIT 许可证](LICENSE)。
