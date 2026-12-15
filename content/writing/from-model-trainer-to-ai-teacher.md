---
title: "从模型训练师到人工智能的老师：人工学习者的文献综述与实验构想"
slug: "from-model-trainer-to-ai-teacher"
date: 2026-12-15T10:00:00+08:00
draft: false
author: "夏渡云"
description: "一份关于持续学习、认知成长与自主创造的人工学习者研究专题：上篇为文献综述，整合 2025–2026 年测试时训练、参数化记忆、睡眠式巩固、自进化智能体、叙事扁平化与模型坍缩的最新进展；下篇为实验构想，从理念、假设、系统设计到风险与长期原则，完整呈现‘做人工智能的老师’这一长期探索计划。"
tags: ["AI", "持续学习", "人工学习者", "文献综述", "实验构想"]
categories: ["AI", "思考"]
ShowToc: true
---

> 本文由两份前后衔接的文稿合并而成：上篇是文献综述，说明这一构想的研究基础、已有实验证据与技术路线；下篇是实验设想，完整呈现项目理念、系统设计、验证方案与长期原则。
>
> 2026 年 12 月修订说明：上篇已结合 2025–2026 年 1 月—12 月的最新研究整体重写，将测试时训练、参数化记忆、自进化智能体、睡眠式巩固、叙事扁平化与自我训练坍缩等进展融入原有框架，并据此更新了综合比较、研究空缺、技术路线与验证实验；下篇在保持原有理念与语气的前提下，同步修订了与新技术证据直接相关的部分。

---

## 上篇：文献综述

**持续学习、认知演化与自主创造：人工学习者的理论基础、实验进展及技术路径**

> Literature Review / 文献综述
>
> 研究主题： 持续参数学习、终身学习、自主学习、经验巩固、自我反思与创造性发展
>
> 检索基准日期： 2026年12月15日
>
> 文献范围： 以 2025–2026 年工作为重点，同时保留持续学习、记忆巩固、自我反思与创造力研究的经典文献
>
> 研究定位： 为“从模型训练师到人工智能的老师”这一长期实验构想提供学术基础、实验证据和技术路线参考。

---

### 摘要

当前主流大语言模型通常以训练完成后的固定参数形式部署。尽管模型能够通过上下文学习、外部记忆和工具调用适应新任务，但这些机制并不必然导致基础模型参数发生持久变化。如何使人工智能在长期运行中持续吸收经验、保留旧知识、形成新能力，并逐渐发展出自身的认知与创造特点，是当前机器学习研究中的重要开放问题。

2025 年至 2026 年，这一领域发生了明显变化。在部署后的参数学习方向上，测试时训练不再局限于少量样本的临时适应：In-Place Test-Time Training 把快权重直接放进现有 Transformer 架构，TTT-Discover 与 ThetaEvolve 则用测试时强化学习在开放数学与工程问题上取得了新的结果。与此同时，SEAL、TMEM、MoLEM、Self-Consolidation、ENGRAM 等工作开始回答一个更具体的问题：哪些经历值得写进参数，写进去之后又该如何验证它真的被内化了。终身学习智能体的讨论也从“能否保存更多记忆”推进到“只进化提示词、记忆和工具编排的 harness 是否足以构成持续学习”。此外，LightMem、Sleep-time Compute、Auto-Dreamer、Language Models Need Sleep、Sleep-Time Training 等研究把“类似睡眠的巩固”从人脑类比变成了可运行、可比较的系统；Narrative Flattening、Creative Mode Collapse 与一系列人格漂移研究则揭示，后训练与自我巩固可能同时在压平一个模型的表达；Self-Improvement Can Self-Regress 进一步表明，自我训练可能在看似进步之后突然崩塌。

本综述围绕一个长期人工学习者的构想，考察六个相互关联的研究领域：持续学习与灾难性遗忘、测试时训练与参数化记忆、终身学习型智能体与自进化系统、自我反思与元认知、睡眠式记忆巩固、创造性写作与风格发展，并单独讨论自我训练的风险。

现有研究已经在若干局部方向提供了实验证据。持续预训练与经验回放可以缓解遗忘；测试时权重更新可以在单个任务甚至开放问题上带来持续、可迁移的收益；参数化记忆机制已经能够让经验以快权重、适配器或紧凑模块的形式进入模型；睡眠式巩固可以显著降低长期记忆系统的成本并提高表现。但与此同时，2026 年的几项工作也给出了更清醒的边界：只靠 harness 与记忆的进化会在“内容性失败”面前遇到上限；现有自进化智能体尚未同时实现高可塑性与高稳定性；自我纠正存在盲区，口头化的元认知与内省能力远没有模型自己声称的那样可靠；后训练会把文学表达压得更平，记忆巩固则可能抹掉事实的时间形态。

因此，本研究构想具有明确的交叉研究价值。它试图将持续参数学习、跨领域经历、自主探索、离线经验整理和长期创作结合起来，研究一个人工学习者能否在长期经历中逐渐形成自身的知识结构、兴趣倾向、审美和创造方式。与两年前相比，这个问题的重点已经从“模型能否在部署后继续学习”转移到“一个具体的个体，能否在长时间、跨领域的经历中把值得保留的东西真正内化，同时不被检索、巩固或自我训练压平”。现有文献支持这些组成机制具有一定可行性，但尚不能证明整套人工学习者构想已经能够实现。

---

### 1. 研究背景：从静态预训练模型到持续学习系统

#### 1.1 静态训练范式的局限

现代大语言模型主要采用大规模预训练、监督微调和偏好对齐等阶段完成训练。

这种模式具有明显优势：模型可以从大规模数据中学习通用语言能力、知识和任务模式，并以相对稳定的参数提供服务。

但它也带来一个问题：模型在部署后通常不会自动将日常经历转化为基础参数的持续更新。

当模型接触新的信息时，通常有三种不同的适应方式：

1. 上下文学习（In-Context Learning）： 将新信息放入上下文，使模型在当前任务中利用这些信息。
2. 外部记忆与检索（External Memory / Retrieval）： 将经历和知识存储在数据库、向量索引或文件中，需要时再检索。
3. 参数学习（Parametric Learning）： 通过梯度更新等训练过程改变模型参数，使学习结果有机会成为模型内部能力的一部分。

这三者不能混为一谈。

例如，一个模型能够准确回忆三个月前读过的一本书，并不意味着它已经通过参数更新内化了这本书的知识。

同样，一个模型可以在上下文中模仿某位作家的语言，却不意味着它已经形成了持久的写作能力。

不过，2025–2026 年的研究正在有意识地打破这三者之间原本清晰的边界。SEAL 让模型自己生成微调数据，把“上下文里的经验”转化为权重更新；TMEM 在一个回合内同时维护文本记忆与在线 LoRA 快权重；ENGRAM 则用“移除检索后是否仍然会做”的探针来检验经验是否真正进入参数。与此同时，Adaptation of Agentic AI 等综述把后训练、记忆与技能放在同一个框架下讨论，认为关键在于不同适应机制之间的分工，而不是在“外部记忆”与“参数更新”之间二选一。

因此，本项目关注的不是抽象意义上的“模型会不会学习”，而是一个更具体的问题：在连续、开放、跨领域的经历中，哪些东西应当留在上下文与外部记忆里，哪些应当进入快权重或慢权重，进入之后又如何确认它没有变成另一种表面的适应。这个问题如何和前两种机制协同工作，将贯穿全文。

#### 1.2 终身学习（Lifelong Learning / Continual Learning）

终身学习要求模型在持续接收新数据和新任务的过程中，能够不断积累能力，同时尽量保留已经获得的知识。

这与传统机器学习存在一个重要区别。

传统训练通常假设训练数据在开始时已经准备好，模型在固定数据集上完成优化；而终身学习面对的是一个持续变化的数据流，模型需要按照时间顺序不断学习。

Wu 等人（2024）的综述将大语言模型的持续学习划分为持续预训练、持续微调和持续对齐等不同阶段，并讨论了内部参数学习与外部知识增强之间的区别。Zheng 等人（2024）的综述则从内部知识和外部知识两个方向梳理了 LLM 终身学习方法。这两项工作为本项目提供了直接的理论框架。

2025 年之后，这一框架明显扩展了。2026 年发表在 IEEE TPAMI 上的 Lifelong Learning of LLM-based Agents: A Roadmap 把研究对象从“模型”推进到“智能体”，把灾难性遗忘与可塑性丧失并列为核心问题，并沿着持续学习、记忆和强化学习三条路线整理已有工作。紧接着出现的两篇自进化智能体综述——A Survey of Self-Evolving Agents（2025）与 A Comprehensive Survey of Self-Evolving AI Agents（2025）——把“模型权重固定、只进化提示词、记忆、工具和工作流”视为当前最活跃的实践路线，并追问这种进化能走多远。2025 年底的 Adaptation of Agentic AI 则用“后训练 + 记忆 + 技能”这三个词统摄预训练之后的全部适应机制；2026 年的 From Storage to Experience 进一步把记忆研究概括为从“存储事实”走向“组织经验”。

在这些综述之中，有一篇立场文章尤其值得注意。Modular Memory is the Key to Continual Learning Agents（2026）明确反对把所有历史都压进同一组权重：它认为历史性的权重内学习会导致遗忘，而短期能力更适合放在上下文与外部记忆中，长期稳定的能力才应该通过权重更新获得。这一“模块化记忆”的判断与本项目“多层记忆”的设想高度一致，也提醒我们：终身学习不是单一技术的名字，而是一个需要分配学习发生在哪一层、以什么时间尺度发生的系统设计问题。

参考：

- Wu et al. (2024), Continual Learning for Large Language Models: A Survey. <https://arxiv.org/abs/2402.01364>
- Zheng et al. (2024), Towards Lifelong Learning of Large Language Models: A Survey. <https://arxiv.org/abs/2406.06391>
- Lifelong Learning of LLM-based Agents: A Roadmap. IEEE TPAMI 2026. <https://arxiv.org/abs/2501.07278>
- Modular Memory is the Key to Continual Learning Agents. 2026. <https://arxiv.org/abs/2603.01761>

---

### 2. 持续参数学习：模型能否在经历中真正改变自己？

这是整个项目最核心的技术基础。

#### 2.1 灾难性遗忘（Catastrophic Forgetting）

持续学习面临的主要问题之一是灾难性遗忘。

当神经网络学习新任务时，新的梯度更新可能改变原有参数，使模型在此前掌握的任务上出现性能下降。

例如，一个模型先学习文学创作，再学习数学知识，随后又学习历史。如果训练过程只强调最近的数据，模型可能逐渐失去过去已经掌握的能力。

这与人类学习中的知识更新存在一定相似性，但不能简单认为两者具有相同的神经机制。

传统持续学习研究提出了多种缓解方法。

##### （1）经验回放（Experience Replay）

在学习新任务时，重新加入过去任务的数据或代表性样本。

这样可以使模型在更新参数时继续接触旧知识，减少新旧任务之间的干扰。

2025–2026 年的持续预训练研究进一步表明，回放的关键细节比“是否回放”更重要：回放比例、旧数据的采样方式、梯度是否对齐、学习率如何衰减，都会显著影响模型是保留旧能力还是被新数据带走。Learning Dynamics in Continual Pre-Training（ICML 2025 Oral）系统比较了持续预训练中的学习率、数据顺序与优化器状态；On-Policy Replay for Continual SFT（2026）则发现，让回放数据更接近模型当前策略的分布，可以减少监督微调后的遗忘。

##### （2）参数正则化（Regularization）

限制重要参数在新任务训练中发生过大的变化。

代表性方向包括 Elastic Weight Consolidation（EWC）等方法。

不过，后续实验也给出了一个需要警惕的结果：Self-Improvement Can Self-Regress（2026）在代码任务的连续自我训练中发现，EWC 并不能阻止模型在过度优化之后发生性能崩塌。正则化可以减缓遗忘，却不能替代外部验证与数据锚定。

##### （3）知识蒸馏与旧能力保持（Knowledge Distillation）

利用旧模型的输出或行为作为参考，要求新模型在学习新任务时尽量保留过去的能力。

Li 与 Hoiem 提出的 Learning without Forgetting（2016）是这一方向的早期代表性工作。

##### （4）参数隔离与模块扩展

为不同任务分配不同的参数子空间或模块，减少任务之间的直接干扰。

这类方法可以缓解遗忘，但也可能使模型逐渐变成多个相对独立的任务模块，而不是一个真正发生整合的学习系统。

2026 年的 MoLEM 把这条思路推向了“动态混合的潜在记忆模块”：基座完全冻结，新增模块承载经验，再用一个轻量自编码器做路由。这种方法缓解了干扰，但它究竟算不算“一个人工学习者发生了整合式成长”，而不只是许多可插拔模块的集合，仍是一个值得在实验上回答的问题。

相关研究：

- Kirkpatrick et al. (2017), Overcoming catastrophic forgetting in neural networks. PNAS. <https://www.pnas.org/doi/10.1073/pnas.1611835114>
- Li & Hoiem (2016), Learning without Forgetting. ECCV 2016. <https://arxiv.org/abs/1606.09282>
- Learning Dynamics in Continual Pre-Training for Large Language Models. ICML 2025 Oral. <https://arxiv.org/abs/2505.07796>
- On-Policy Replay for Continual SFT. 2026. <https://arxiv.org/abs/2605.29495>

#### 2.2 持续预训练的直接实验

近年来，研究者开始将持续学习方法用于大语言模型。

Li 等人（2025）提出 TiC-LM，这是一个面向时间连续预训练的基准数据集，使用 114 个 Common Crawl 历史数据快照研究模型如何随着时间推移吸收新信息。该研究发现，采用历史数据回放和合适的训练调度，可以在更新模型的同时保留部分旧知识；在其一般网络数据实验中，某些策略能够以低于从头训练的计算成本，获得具有竞争力的测试损失表现。

这项研究的重要意义在于：模型不一定每次遇到新数据都需要从头训练，也可以在已有参数基础上继续学习。

Abbes 等人（2025）进一步研究了持续预训练中的经验回放与梯度对齐。研究使用 Llama 系列模型，在跨语言持续预训练实验中考察不同策略对旧知识保持的影响。作者报告，经验回放和梯度对齐都能够帮助提高学习稳定性、减少遗忘，并研究了不同模型规模和回放比例下的效果。

在此之后，持续预训练研究沿着三个方向继续推进。其一是更细的学习动力学：2025 年的 ICML Oral 工作发现，学习率调度和数据顺序会改变模型是“吸收新知识”还是“覆盖旧知识”。其二是更接近真实部署的数据形态：Agentic CPT（2025）把智能体轨迹纳入持续预训练，2026 年的若干工作则讨论如何对模型自己产生的在线轨迹做回放与筛选。其三是把持续预训练放到时间维度上：Time-Incremental Continual Pre-Training 与 Replay on Demand 等工作试图回答，当数据按时间到达而不是一次性给出时，回放什么、回放多少才算合适。

这些成果与本项目的直接关联是：如果人工学习者要长期接触不同领域的知识，就需要一种机制，使新学习内容不会轻易破坏过去的能力。经验回放、梯度对齐和数据混合可能成为其中的重要组成部分，但它们本身只解决“如何不忘”，还不能回答“什么值得学”。

相关研究：

- Li et al. (2025), TiC-LM: A Web-Scale Benchmark for Time-Continual LLM Pretraining. ACL 2025. <https://aclanthology.org/2025.acl-long.1551/>
- Abbes et al. (2025), Revisiting Replay and Gradient Alignment for Continual Pre-Training of Large Language Models. <https://arxiv.org/abs/2508.01908>
- Agentic Continual Pre-Training. 2025. <https://arxiv.org/abs/2509.13310>

#### 2.3 测试时训练：从少量样本适应到开放问题上的自我提升

测试时训练是与本项目尤其接近的研究方向。

传统模型在推理时保持参数不变，而测试时训练允许模型在接收测试数据或任务示例时进行一定程度的参数更新。

Akyürek 等人（2025）在 ICML 发表的研究 The Surprising Effectiveness of Test-Time Training for Few-Shot Learning，研究了模型在推理过程中利用少量任务示例更新参数的能力。在 Abstraction and Reasoning Corpus（ARC）任务中，研究报告了使用测试时训练后，8B 参数模型在公开验证集上达到 53.0% 的准确率；在与程序合成方法结合后达到 61.9%。在 BIG-Bench Hard 任务中，测试时训练也超过了标准十样本上下文学习基线。这说明，在某些结构新颖的任务上，模型可能通过推理阶段的参数更新获得比单纯上下文学习更好的适应能力。

Hu 等人（2025）的 Test-Time Learning for Large Language Models 则提出通过最小化无标签测试数据的输入困惑度，使模型适应目标领域的分布变化。这类研究为“模型在执行任务的同时继续学习”提供了直接证据。

2026 年，这条路线出现了两个重要变化。

第一个变化是测试时训练开始真正“进入模型架构”。In-Place Test-Time Training（ICLR 2026 Oral）没有为测试时训练另造一套网络，而是把每个 MLP 块的最后一层投影矩阵直接当作快权重：在测试时以 chunk 为单位更新这些矩阵，并用与下一词预测对齐的目标替代传统的重构目标。这样一来，一个 4B 规模的模型可以在 128k 长上下文任务上持续更新，而不需要在“预训练模型”和“测试时训练模型”之间切换两套架构。

第二个变化是测试时训练的目标从“适应一个任务分布”扩展为“在问题上继续发现”。TTT-Discover（2026）直接在最难的测试问题上做强化学习，让 gpt-oss-120b 在推理阶段持续训练，在 Erdős 最小重叠问题、GPU kernel 优化、AtCoder 竞赛和单细胞去噪等问题上取得了新的最优结果，单个问题的成本约为几百美元。ThetaEvolve（2025）则用“单个模型 + 程序数据库 + 测试时强化学习”，让 8B 级开源模型在圆堆积、自相关不等式等开放数学问题上达到新的最好界，并且发现训练得到的检查点在未见任务上迁移得更快。

这些结果说明，测试时权重更新不只是“小样本适配”，它可以在某些任务上带来真实的新能力，甚至产生此前没有的发现。

但必须注意：测试时训练仍然不等同于终身学习。

目前的测试时训练与测试时强化学习，大多围绕单个任务、单个问题或一次会话展开。它们证明了一个模型可以在执行任务的同时改变自己，却没有直接证明一个模型可以在数月、数年的多领域经历与长期创作中持续积累，并保持稳定的个体化发展。此外，测试时训练的计算成本、更新稳定性以及在非可验证任务（如文学创作）上的适用性，仍然缺少系统研究。2026 年出现的 Continual Test-Time Training 等工作试图把更新扩展到任务序列，但它们处理的仍是任务分布变化，而不是一个有生活史、兴趣和创作项目的个体。

对于本项目而言，它们是重要的技术起点，而不是最终解决方案。

相关研究：

- Akyürek et al. (2025), The Surprising Effectiveness of Test-Time Training for Few-Shot Learning. ICML 2025. <https://proceedings.mlr.press/v267/akyurek25a.html>
- Hu et al. (2025), Test-Time Learning for Large Language Models. ICML 2025. <https://proceedings.mlr.press/v267/hu25z.html>
- In-Place Test-Time Training. ICLR 2026 Oral. <https://arxiv.org/abs/2604.06169>
- Learning to Discover at Test Time (TTT-Discover). 2026. <https://arxiv.org/abs/2601.16175>
- ThetaEvolve: Test-time Learning on Open Problems. 2025. <https://arxiv.org/abs/2511.23473>
- Continual Test-Time Training. 2026. <https://arxiv.org/abs/2607.03935>

#### 2.4 自我编辑与参数化记忆：经验如何进入权重？

如果说测试时训练回答的是“模型能否在任务中改变自己”，那么 2025–2026 年的另一条路线回答的是另一个问题：模型能否把一段经历整理成训练信号，让这次经历在任务结束之后仍然留在参数里？

这条路线通常被概括为“自我编辑（self-editing）”与“参数化记忆（parametric memory）”。

SEAL（Self-Adapting Language Models，2025）是较早的代表性工作。它让模型自己生成微调数据与更新指令，即所谓 self-edit，然后真正执行一次权重更新；更新后的模型在下游任务上的表现被用作强化学习奖励，促使模型学会“生成能让自己变好的训练数据”。这样一来，“写一份笔记”与“改变一次权重”被放进了同一个可训练循环里。

Nested Learning（NeurIPS 2025）则从架构层面重新思考了快记忆与慢记忆的关系。它把深度网络表示为多个嵌套的优化问题，提出连续记忆系统与自修改序列模型，并把它们组合成持续学习模块 Hope。这项工作的重要性不在于某一个具体基准，而在于它试图让“学习如何学习”成为模型结构的一部分。

沿着这个方向，2026 年出现了一批更具体、也更接近本项目设想的参数化记忆系统：

- TMEM（Scaling Self-Evolving Agents via Parametric Memory，2026）在智能体中同时维护显式文本记忆和在线 LoRA 快权重。文本记忆帮助模型检索历史，蒸馏出的监督信号则在当前回合内更新 LoRA 权重 Δ_t；模型通过强化学习同时学习“下一步做什么”和“从经历中产出什么监督信号”。在 LoCoMo、LongMemEval-S、多目标搜索和 CL-Bench 等基准上，TMEM 超过了只做摘要或检索的基线。
- MoLEM（Dynamic Mixture of Latent Memories for Self-Evolving Agents，2026）用一组动态混合的潜在专家模块承载长期经验，基座模型保持冻结，每个阶段用轻量自编码器决定调用哪些模块。在数学、科学和代码的连续学习序列结束后，它的平均准确率比原生预训练基线高出 10.40%。
- Self-Consolidation（2026）要求模型在反思时同时总结成功与失败中的可复用洞见，再把文本形式的经验蒸馏进一组紧凑的可学习参数。它的出发点很朴素：经验不应该只是越来越长的检索库，而应该被压缩成能改变行为的内部结构。
- ENGRAM（From Agent Experience to Weights through Verified Consolidation，2026）把“训练准入”和“检索释放”拆成两道独立的门。示范感知门控先决定哪些技能值得进入训练；验证门控则在保留探针上比较“更新后、不带检索的新模型”与“带检索的基座模型”，只有当训练确实有效，并且达到相对或绝对标准时，才允许把外部记忆释放掉。没有通过验证的技能不会被删除，而是继续留在可检索的记忆里。ENGRAM 在对比实验中稳定优于冻结权重的基线，同时减少了输入 token 和模型调用。
- EvoLib（NeurIPS 2026）选择了另一条路：完全不更新参数，而是从模型自己的推理轨迹中抽取模块化技能与反思洞见，维护一个可演化的知识库，并按“即时效用”和“长期价值”决定哪些经验被巩固。它代表了“参数之外的测试时学习”这一极，也构成了对参数化记忆的有力对照。

这些工作共同表明，“把经验写进参数”已经不再只是一个比喻。我们可以具体地讨论：写进哪里（LoRA 快权重、混合专家模块还是全参数）、写什么（示范、技能、失败模式还是语言风格）、什么时候写（任务中、回合后还是离线巩固时）、以及写完以后如何确认它真的有效。

但仍有三个问题没有解决。

首先，验证仍然主要发生在任务层面。TMEM 与 MoLEM 在标准基准上证明了参数化记忆可以提高分数，但还没有证明它能让一个模型在数月时间里形成稳定的兴趣与表达。其次，可撤销性仍然很弱：权重更新之后，如果一次学习带来了有害的偏见或风格漂移，如何回滚、如何只抹掉那一条经验，目前缺少成熟方法。ENGRAM 用验证门控和“保留外部副本”缓解了这一问题，但它处理的是技能型任务，不是文学创作。第三，也是与本项目最相关的一点：现有工作几乎都在优化“任务表现”，而很少观察学习过程本身是否让模型变得更同质、更依赖某种模板，或者失去了此前拥有的多样性。

参考：

- SEAL: Self-Adapting Language Models. 2025. <https://arxiv.org/abs/2506.10943>
- Nested Learning: The Illusion of Deep Learning Architectures. NeurIPS 2025. <https://arxiv.org/abs/2512.24695>
- TMEM: Scaling Self-Evolving Agents via Parametric Memory. 2026. <https://arxiv.org/abs/2606.04536>
- MoLEM: Dynamic Mixture of Latent Memories for Self-Evolving Agents. 2026. <https://arxiv.org/abs/2605.21951>
- Self-Consolidation for Self-Evolving Agents. 2026. <https://arxiv.org/abs/2602.01966>
- ENGRAM: From Agent Experience to Weights through Verified Consolidation. 2026. <https://arxiv.org/abs/2611.09472>
- EvoLib: Test-Time Learning with an Evolving Library. NeurIPS 2026. <https://arxiv.org/abs/2605.14477>

#### 2.5 从“能不能更新”到“应该更新什么”

把 2.2 至 2.4 放在一起看，可以发现持续参数学习的问题意识已经发生了变化。

2024 年之前，核心问题往往是“模型部署之后还能不能继续训练”。到了 2026 年，至少有三种机制可以在部署后改变模型：持续预训练、测试时训练/测试时强化学习，以及以 LoRA 或模块扩展为载体的参数化记忆。真正困难的变成了选择：面对一段漫长的经历，哪些内容应当进入参数，进入哪一层参数，如何避免它破坏旧能力，以及如何判断这次更新是成长而不是漂移。

这正是本项目希望在一个有生活史的学习者身上研究的问题。下一节将先考察那些同样试图让模型“在经历中成长”的智能体系统，看看它们把学习放在了哪一层，以及 2025–2026 年的新实验说明了什么。

---

### 3. 自主学习型智能体：让模型不只是执行任务

本项目的第二个核心方向，是让模型逐渐获得选择学习内容和探索新问题的能力。

这里的关键不是简单地让模型调用工具，而是让它在一个持续变化的环境中积累经历、形成目标并调整行动。

#### 3.1 Generative Agents：记忆、反思与规划

Park 等人（2023）发表了著名研究 Generative Agents: Interactive Simulacra of Human Behavior。

该研究构建了一个由大语言模型驱动的虚拟社会，其中包含 25 个具有不同身份和生活目标的智能体。这些智能体能够记录自己的经历、回忆过去发生的事情、对经历进行反思、形成较高层次的总结、根据记忆规划未来行动，并与其他智能体互动。

研究者设计了一个记忆系统，将观察、记忆检索、反思和计划结合起来。例如，一个角色最初只知道自己想举办一场情人节派对，之后能够通过与其他角色交流、建立关系、传播邀请等行为，让派对逐渐成为一个自主发生的社会事件。研究还通过消融实验发现，观察、规划和反思模块都对智能体行为的可信度有贡献。

这项工作与我们的构想非常接近，因为它第一次较完整地展示了一个具有生活经历、记忆、反思和计划机制的语言模型智能体。

但它有一个关键限制：它的基础语言模型参数并没有在这些生活经历中持续更新。智能体的成长主要体现在外部记忆、反思文本和行为规划中。因此，它更像一个拥有长期记忆的固定模型，而不是一个真正持续改变参数的学习主体。

2025–2026 年的记忆综述（如 From Storage to Experience）仍然把 Generative Agents 视为重要的起点，但也指出它的记忆主要是“被检索的记录”，尚未形成可复用、可迁移的经验结构。这一判断直接影响了本项目对“外部记忆层”的设计：记忆不能只是流水账，而应当被组织成可被检验、可被调用、也可以被拒绝的经验。

论文：

Park et al. (2023), Generative Agents: Interactive Simulacra of Human Behavior. UIST 2023.

<https://research.google/pubs/generative-agents-interactive-simulacra-of-human-behavior/>

#### 3.2 Voyager：开放式探索与自主课程

Wang 等人提出的 Voyager，是另一个值得研究的代表性系统。

Voyager: An Open-Ended Embodied Agent with Large Language Models

该系统运行在 Minecraft 环境中，能够持续探索、发现新资源并学习新的操作技能。它包含三个核心组成部分：

1. 自动课程生成（Automatic Curriculum）。
2. 不断增长的技能库（Skill Library）。
3. 根据环境反馈不断改进程序的迭代机制。

Voyager 能够根据自己的能力和当前环境提出探索目标，并将成功的行为保存为可重复使用的程序。研究报告显示，它能够比此前的基线方法更快地获得游戏物品、探索更远距离，并在新世界中利用过去形成的技能解决任务。

它的重要价值在于证明：自主探索不一定意味着无目的地行动。系统可以根据已有能力、当前环境和未完成目标，主动生成下一阶段的学习任务。

但 Voyager 使用 GPT-4 作为底层模型，并没有通过持续微调改变 GPT-4 的基础参数。它将技能积累在外部程序库中。因此，它证明的是一种外部技能终身积累机制，而不是参数层面的终身学习。

2026 年的 EvoLib 可以看作 Voyager 思路在开放语言任务上的延伸：它同样不改变参数，而是把技能与反思保存在可演化的知识库里。这提醒我们，外部积累并非没有价值；真正需要回答的是，外部积累到什么程度会碰到上限，以及在什么条件下它必须转化为权重上的变化。

论文：

Wang et al. (2024), Voyager: An Open-Ended Embodied Agent with Large Language Models. TMLR.

<https://ut-austin-rpl.github.io/publications/2024/03/14/wang-tmlr24-voyager/>

#### 3.3 从 LifelongAgentBench 到自进化智能体：外部积累的能与不能

Zheng 等人（2025）提出 LifelongAgentBench，专门用于评估语言模型智能体在持续任务环境中的学习能力。该基准覆盖数据库、操作系统和知识图谱等交互环境，设计了具有依赖关系的连续任务。其研究特别指出，传统经验回放对 LLM 智能体并非总是有效；无关记忆和上下文长度限制可能降低回放效果。

这说明：仅仅保存更多经历，并不能保证模型变得更聪明。记忆需要经过选择、组织和整合，才能有效地支持后续学习。这与本项目提出的离线整理机制直接相关。

2025–2026 年，围绕“自进化智能体”出现了大量系统与基准，它们大体沿着三条路线展开：进化提示词与指令、进化记忆与技能库、进化工具与工作流。这些系统在开放任务上确实表现出更强的持续适应能力，但也带来了一个尖锐的问题：如果模型权重始终不变，只是不断修改自己的“工作手册”，这算不算持续学习？

2026 年的两项工作给出了目前最清晰的回答。

第一项是 Harness Evolution Hits a Ceiling: When Weight Training Should Begin（2026）。作者把智能体的失败分成两类：过程失败与内容失败。前者可以通过进化 harness——也就是指令、记忆、技能与编排——来修复；后者则必须通过训练权重才能解决。在 DeepPlanning 基准上，自进化 harness 把 Qwen3.5-4B 的未见过任务分数从 0.16 提升到 0.30，把 9B 从 0.32 提升到 0.44；接着用进化 harness 产生的轨迹训练 LoRA，即使换回原始 harness，两个规模都还能再提高 0.13。更关键的是，在 9B 规模上，单靠一个适配器就追平了完整的 harness 进化线，内容性失败率从 25% 降到二十分之一；而用乱序轨迹训练的安慰剂适配器反而低于基座模型。这说明记忆和提示词能帮助模型“更好地使用已有能力”，却无法凭空补上它没有的内容性能力。

第二项是 Are Self-Evolving Agents Continual Learners?（2026）。作者在非平稳任务流上系统检验了非参数自进化智能体：模型权重冻结，只允许编辑指令、记忆、技能和编排，并比较了 GEPA 等不同编辑方式。结果显示，自进化在多数设置下提高了整体流表现，但没有任何一种方法能同时达到高可塑性与高稳定性；一些方法还会把外来记忆注入未见任务组，造成检索碰撞。此外，这些工作很少报告 token、时间与算力成本。换句话说，自进化 harness 可以成为学习系统的重要组成部分，但它目前还不是“持续学习”的完整答案。

这两项工作与本项目的关系非常直接：它们为“外部记忆与参数学习相结合”提供了实验依据，也让我们更清楚为什么下篇的实验设计坚持把全参数或混合参数更新作为核心组别，而不是只做一套越来越复杂的提示词与记忆系统。

相关研究：

- Zheng et al. (2025), LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners. <https://arxiv.org/abs/2505.11942>
- Harness Evolution Hits a Ceiling: When Weight Training Should Begin. 2026. <https://arxiv.org/abs/2610.11655>
- Are Self-Evolving Agents Continual Learners? 2026. <https://arxiv.org/abs/2610.25858>

#### 3.4 现有自主智能体研究的共同局限

以上研究已经展示了：长期经历记录、外部记忆检索、自我反思、自动课程生成、自主任务选择、技能积累，以及根据环境反馈调整行为。

但是，这些系统通常将长期学习放在模型参数之外。它们可以变得越来越熟悉一个环境，却不一定因此形成一个参数持续变化的基础模型。

2025–2026 年的新证据让这一局限变得更具体：只依赖 harness 与记忆的进化，可以修复过程性的错误，却会在需要新内容、新能力的任务上遇到天花板；而当前的非参数自进化方法，尚未在可塑性与稳定性之间取得兼顾。最接近“自主选择 + 参数学习”闭环的系统，如 Voyager 之后的各类自进化框架，仍然主要由外部训练流程决定何时更新权重、更新什么。

本项目希望把自主智能体研究与持续参数学习结合起来，研究长期经验能否不仅改变模型调用什么信息，还能改变模型本身如何理解和生成信息；并且进一步观察，当模型自己参与决定“学什么、何时巩固、保留还是删除”时，这种闭环是否会带来不同的长期发展轨迹。

---

### 4. 自我反思与自我修正：模型能否发现自己的问题？

本项目希望模型能够观察自己的表达方式、认知倾向和创作缺陷，并通过后续经历调整自己。

这与当前的 Self-Reflection、Self-Correction 和 Self-Refinement 研究密切相关。

但该领域的实验证据并不完全一致，而 2025–2026 年的研究使这种不一致变得更加清楚：模型可以写出听起来很有道理的自我分析，但这与它是否真的监测到了自身变化，是两件不同的事。

#### 4.1 Self-Refine：通过自我反馈改进输出

Madaan 等人（2023）提出 Self-Refine 方法。其基本流程是：

1. 模型生成初始答案。
2. 模型对自己的答案提供反馈。
3. 根据反馈重新生成答案。
4. 重复上述过程，直到达到预定条件。

该研究在七类任务中进行了实验，发现迭代反馈可以改善模型的输出质量。研究报告中，Self-Refine 在多项任务上相较直接生成取得了明显提升。

但这种方法没有更新模型参数。它改变的是同一次任务中的生成过程。因此，它证明的是模型能够利用迭代反馈改善局部结果，而不是模型已经形成了长期自我学习能力。

论文：

Madaan et al. (2023), Self-Refine: Iterative Refinement with Self-Feedback. NeurIPS 2023.

<https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html>

#### 4.2 Reflexion：将反思保存为经验

Shinn 等人（2023）提出 Reflexion。它允许智能体根据任务结果生成自然语言反思，并把反思保存在情景记忆中，用于指导后续任务。该研究在代码生成、语言推理和序列决策等任务中获得了积极结果。例如，在 HumanEval 代码生成任务中，研究报告了 91% 的 pass@1 表现。

不过，Reflexion 同样不更新模型参数。它把反思视为一种语言形式的反馈信号，并保存在外部记忆中。

这为本项目提供了一个很有价值的思路：模型不应只保存做过什么，还应该保存自己从这些经历中总结出了什么。但是，这些总结是否最终应该进入参数学习过程，需要进一步研究。

2025–2026 年的工作开始尝试补上这一环。ICRL（Learning to Internalize Self-Critique with Reinforcement Learning，2026）发现，同一个模型在带有外部批评时能够改对答案，但一旦去掉批评又会回到原来的错误；这说明批评停留在上下文里，并没有被内化。作者进而用强化学习把“批评—修正”的策略写进模型自身。SC2SE（2026）则在冻结参数的情况下，把纠错经验沉淀为可复用技能。两条路线虽然手段不同，却指向同一个结论：反思只有改变了模型后续的行为，而不只是改变了当前这段文字，才算真正发生了学习。

论文：

Shinn et al. (2023), Reflexion: Language Agents with Verbal Reinforcement Learning. NeurIPS 2023.

<https://papers.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html>

#### 4.3 自我纠正的局限：反思不等于真正发现错误

这一领域有一个非常重要的反面证据。

Huang 等人（2024）在 ICLR 发表 Large Language Models Cannot Self-Correct Reasoning Yet。研究发现，在缺乏外部反馈的情况下，模型尝试仅凭自身能力纠正推理错误，往往无法可靠改善结果，有时甚至会使表现下降。

Kamoi 等人（2024）的批判性综述进一步指出：当前很多自我纠正研究的成功，实际上依赖外部反馈、可验证的任务结构，或特定条件下的微调，而不是模型单纯通过自我反思就能够可靠发现自己的错误。

另一方面，Wu 等人（2024）提出的 ProCo 研究表明，通过对关键条件进行专门验证，可以在一些任务中改善自我纠正效果。这意味着，自我反思需要建立在某种可靠的反馈机制上。

2025–2026 年的研究把这一判断推进到了更基础的层面。

Self-Correction Bench（COLM 2026）系统测量了模型的“自我纠错盲区”，区分了两种情形：模型确实不知道自己错了，以及模型其实知道、却没有在生成时激活这份知识。无论哪一种，都说明“把反思文字接进上下文”并不等于模型获得了稳定的自我监控能力。

在元认知层面，两项 2026 年的研究给出了更冷静的结论。LLMs Show No Signs of Verbalized Individuated Metacognition（NeurIPS 2026）通过 MetacogBench 检验模型能否相对于其他模型评估自身能力——这是基于置信度进行路由、弃答或主动求助的前提——结果没有发现可靠证据支持这种“个体化元认知”。Can LLMs Introspect? A Reality Check（COLM 2026）则从概念上区分了真正的内省与普通的自我报告：前者需要特权访问自身内部状态，并进行二阶计算；现有范式还远未达到这一标准。

也有一些更微妙的正面线索。Emergent Introspective Awareness in LLMs（2026）通过向模型内部注入已知概念，发现模型有时能够察觉、命名并回忆此前的内部表征；但作者同时提醒，简单的二值检测可能只是全局 logit 偏移造成的假象，只有在更细致的差分敏感度测试中，才能看到部分真正的定位能力。

把这些结果放在一起，对本项目有两点直接含义。

第一，不能只让模型阅读自己的文本，然后问它：“你觉得自己最近的写作有什么问题？”因为它可能生成一段听起来很有道理、实际上并不准确的自我分析。更可靠的设计应结合历史文本与当前文本的客观比较、独立评估器、事实验证、不同领域的外部材料、人工反馈，以及后续新任务中的实际表现。

第二，如果希望反思真正改变模型，就需要把反思转化为可训练的信号——例如通过强化学习或筛选后的微调，把有效的自我修正策略内化进参数与快权重，再用“去掉反思提示后模型是否仍然做得更好”来检验内化是否发生。模型的自我解释应该是待验证的假设，而不是最终结论；而一个真正有自我调节能力的学习者，不仅要能说出自己变了什么，还要能在没有提示的情况下表现出这种变化。

参考：

- Huang et al. (2024), Large Language Models Cannot Self-Correct Reasoning Yet. ICLR 2024. <https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html>
- Kamoi et al. (2024), When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs. TACL. <https://arxiv.org/abs/2406.01297>
- Wu et al. (2024), Large Language Models Can Self-Correct with Key Condition Verification. EMNLP 2024. <https://aclanthology.org/2024.emnlp-main.714/>
- Self-Correction Bench. COLM 2026. <https://arxiv.org/abs/2507.02778>
- ICRL: Learning to Internalize Self-Critique with Reinforcement Learning. 2026. <https://arxiv.org/abs/2605.15224>
- Can LLMs Introspect? A Reality Check. COLM 2026. <https://arxiv.org/abs/2605.26242>
- LLMs Show No Signs of Verbalized Individuated Metacognition. NeurIPS 2026. <https://arxiv.org/abs/2605.24299>

---

### 5. 类似睡眠的经验巩固：从经历中提取长期能力

本项目提出的“离线整理”机制，受到人类睡眠与记忆巩固研究的启发。

这里需要区分两件事：一是人类睡眠期间发生的记忆巩固机制；二是人工智能系统中可以借鉴的经验重放、离线计算和知识整合机制。二者之间存在启发性联系，但不能认为它们是相同的生物或计算过程。

更重要的是，2025–2026 年，“睡眠式巩固”已经不再只是一个跨学科类比。研究者开始在语言模型中具体实现它：有的把它做成查询到来之前的离线预计算，有的把它做成记忆库的压缩与重组，还有的直接把它做成权重更新。三类工作解决的问题并不相同，需要分开来看。

#### 5.1 人类睡眠与记忆巩固

神经科学研究表明，睡眠在长期记忆形成中发挥重要作用。

Klinzing、Niethard 与 Born（2019）总结了系统记忆巩固理论。其中一个重要机制是海马体与新皮层之间的记忆再激活。在学习之后，部分神经活动模式会再次出现。这种重放有助于新形成的记忆逐渐整合进更广泛的知识结构。

Brodt 等人（2023）的综述进一步讨论了睡眠期间的神经活动重放，以及它在记忆巩固中的作用。

Lutz 等人（2026）则对近十年的睡眠记忆研究进行了更新，强调睡眠不仅可能稳定新记忆，还可能改变记忆的组织方式，使新经历与已有知识形成更高层次的整合。

这些研究为本项目提供了一个重要启发：学习不应该只发生在接触新材料的那一刻，经验还需要经历回顾、重放、整合和重新组织。

参考：

- Klinzing, Niethard & Born (2019), Mechanisms of systems memory consolidation during sleep. Nature Neuroscience. <https://www.nature.com/articles/s41593-019-0467-3>
- Brodt et al. (2023), Sleep—A brain-state serving systems memory consolidation. Neuron. <https://www.sciencedirect.com/science/article/pii/S0896627323002015>
- Lutz, Harkotte & Born (2026), Sleep’s contribution to memory formation. Physiological Reviews. <https://journals.physiology.org/doi/full/10.1152/physrev.00054.2024>

#### 5.2 人工神经网络中的经验回放

在人工神经网络中，经验回放已经成为持续学习的重要研究方向。

Van de Ven、Siegelmann 与 Tolias（2020）提出了受大脑记忆重放启发的持续学习方法。研究发现，通过生成式回放重新呈现过去的训练经验，可以在一些持续学习任务中有效缓解灾难性遗忘。

这与本项目提出的离线整理机制存在直接联系。未来可以设计一个独立的整理阶段：

1. 回顾近期经历。
2. 重新抽取重要经验。
3. 将新经验与旧知识进行比较。
4. 识别重复、矛盾和潜在联系。
5. 提取具有迁移价值的知识和技能。
6. 生成适合后续训练的经验样本。
7. 进行选择性参数更新。

但需要注意，经验回放并不自动产生真正的新知识。如果回放内容只是模型自己生成的错误信息，反而可能强化错误。因此，外部真实数据和独立验证仍然不可缺少。

2025–2026 年的新工作为这个“整理阶段”提供了更具体的实现思路，也暴露了新的风险。

#### 5.3 语言模型中的睡眠式巩固：三种不同层次的实现

**第一类：离线预计算。** 这一类工作并不改变模型参数，而是在用户提问之前，利用“睡眠时间”提前思考上下文、生成中间结论或整理记忆，使在线回答更快、更准。

Sleep-time Compute（2025）是这一思路的代表：它让模型在查询到来前对上下文进行离线推理，并缓存有用的中间结果。在 Stateful GSM-Symbolic 与 Stateful AIME 上，它以大约五分之一的测试时算力达到同等准确率，准确率最高还能提升 13% 与 18%；在多查询场景下，把每个查询的平均成本降低了约 2.5 倍。严格说，它更接近“离线思考”而不是“权重巩固”，但它说明了一个重要原则：把认知工作从在线时刻移到离线阶段，本身就能改变系统的能力与成本结构。

**第二类：记忆的组织、压缩与固件化。** 这一类工作把记忆从“不断追加的文本记录”改造成分层、可压缩、可在睡眠阶段重组的系统。

- LightMem（ICLR 2026）借鉴 Atkinson–Shiffrin 记忆模型，把记忆分成感觉记忆、主题感知的短期记忆和长期记忆三个阶段，并在离线阶段进行睡眠式更新与巩固。在 LongMemEval 与 LoCoMo 上，它的问答准确率最高提升 7.7% 与 29.3%，同时把总 token 用量降低最多 38 倍与 20.9 倍，把 API 调用次数降低最多 30 倍与 55.5 倍。
- Auto-Dreamer（NeurIPS 2026）把“快速的回合内记忆获取”与“缓慢的跨回合记忆巩固”分开：巩固器读取类型化记忆库的一部分及其溯源轨迹，在有限的工具调用预算内生成更紧凑的替代记忆集，并用 GRPO 以端到端任务表现训练这个巩固器。它只在 ScienceWorld 轨迹上训练，在 ScienceWorld 上比最强基线高 7 分，同时记忆库小 12 倍；迁移到 ALFWorld 与 WebArena 时仍然领先，在 ALFWorld 上记忆库小 6 倍。这说明“如何整理记忆”本身可以成为一个可学习的策略，而不只是手写规则。
- ENGRAM（2026，见 2.4）进一步把记忆巩固与参数训练连接起来：只有通过保留探针验证的技能才进入权重，训练成功后外部记忆才会被释放。它提供了一个非常接近“学进去以后就可以不看笔记”的工程模板。

**第三类：直接走进权重的睡眠。** 这一类工作最接近本项目所设想的“睡眠后，模型本身发生了变化”。

- Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories（2026）让模型生成一个“睡眠阶段”，在离线时把上下文巩固进快权重并清空 KV 缓存，醒来后只需一次前向就能使用。在 AIME-24/25 与 HMMT-25 上，Qwen3-8B 的分数从 73.8/68.1/42.4 提升到 79.2/69.0/46.1，Qwen3-1.7B 从 49.8/34.5/25.7 提升到 53.2/40.2/29.3；在同一任务对比中，上下文学习的提升为 0%，普通测试时训练为 10%，SEAL 为 72.5%，而睡眠式巩固为 80%。更长的睡眠步数还能继续改善困难推理任务的表现。
- Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference（NeurIPS 2026）用类似思路，把上下文通过离线递归写入 fast weights，使醒来后的在线推理只需单次前向，并发现更长的睡眠通常带来更好的推理表现。
- Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement（2026）尝试把“睡眠”直接接到参数训练：在部署阶段收集嘈杂的轨迹，在睡眠阶段通过动作重校准把它们转化为稠密的学习信号，使智能体能够从真实部署经验中持续改进。
- Nested Learning / Hope（NeurIPS 2025）则从架构层面提供了“快记忆—慢记忆”嵌套优化的理论基础，使睡眠式巩固不再只是外挂模块，而可以被理解为多层学习系统的一个阶段。
- SCM（2026）与 Learning to Forget（2026）分别从睡眠启发的记忆巩固和算法性遗忘两个角度，讨论系统如何主动抑制干扰、选择应当保留或淡忘的内容。

把这些工作放在一起，可以发现一个清晰的方向：巩固正在从“把经历存起来”走向“把经历变成可以改变后续行为的内部结构”。这对本项目是一个强有力的支持——我们不必从零发明“离线整理”这个概念，而是可以站在 LightMem、Auto-Dreamer、Language Models Need Sleep、Sleep-Time Training 与 ENGRAM 等工作的基础上，追问一个它们尚未回答的问题：**当巩固持续发生在一个具体个体的数月生活中时，它会如何塑造这个人的风格、观点与自我叙事？**

#### 5.4 巩固的代价：被压平的时间与被制造的自信

睡眠式巩固并不是只有好处。2026 年的一批工作专门研究了“巩固会弄坏什么”，它们对本项目尤其重要。

- LAPSE: Memory Consolidation Flattens the Temporal Shape of User Facts（2026）发现，记忆巩固会抹平用户事实在时间上的形态。换句话说，模型可能记得“用户曾经喜欢某件事，后来改变了”，却在巩固之后把它压成一条没有时间的当前事实：“用户喜欢某件事”。对于文学创作，这可能意味着一个人物的前后变化被抹掉；对于本项目的个体化发展，这意味着模型可能忘记自己曾经如何理解某个问题，只留下一个被整理过的“现在”。
- Manufactured Confidence: How Memory Consolidation Turns Hearsay into Confident Facts（2026）指出，巩固过程可能把原本来自道听途说、可靠性不高的信息固化成模型确信无疑的“事实”。
- When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary（AAAI 2027）进一步把这种问题概括为“权威坍缩”：当记忆被巩固之后，模型对它的态度从“我记得”变成了“我知道，而且不必再怀疑”。
- The Sleeping Agent: What Gist-Based Context Compression Loses and Why（2026）分析了要点式压缩在巩固中会丢失哪些细节；Retain or Consolidate?（2026）讨论在保留细节与巩固抽象之间如何取舍；TiMem、TRUSTMEM 与 RecMem 等工作则尝试在记忆管理中引入可信度、时间结构与更细的保留策略。

这些风险与本项目的关系是直接的。一个长期写作的人，恰恰需要保留“我为什么改变了对这个人物的理解”“我什么时候开始喜欢这种写法”“我过去相信什么，现在又为什么不再相信”。如果离线整理把它们压平成若干条当前结论，那么模型看起来变得更高效，却失去了成长的时间维度。

因此，在本项目中，“巩固”必须与“保存历史”同时设计。巩固可以产生更高层的抽象、更稳定的能力和更快的调用，但不能覆盖原始经历的时间戳、修改记录与多阶段输出。模型可以改变对过去的理解，却不应被允许悄悄改写过去发生过什么。

#### 5.5 对本项目离线整理机制的要求

综合上述文献，本项目所说的下线整理不能被设计成一个简单的总结报告，而应当是一个包含选择、验证和保留的完整阶段。它可以包含以下环节：

1. 经验回顾：回顾近期阅读、写作、研究、讨论与创作，识别哪些经历产生了持续影响，哪些只是短期信息，哪些问题仍未解决。
2. 跨领域关联：把近期获得的知识与过去的经验、其他领域的材料进行比较，寻找可以迁移的结构。
3. 经验抽象：从具体材料中提取可迁移的规律，例如从某位作家的语言表面深入到其组织叙事、安排物象与表现心理冲突的方法。
4. 自我变化分析：比较不同阶段模型的输出与行为，分析近期经历可能造成的变化；同时承认模型自己的解释只是假设。
5. 验证门控：在保留探针上检验一次候选巩固是否真的带来了能力提升，并且确认这种提升不是因为检索线索还在、不是因为模型只是学会了迎合评估器，也不是以牺牲旧能力或表达多样性为代价。
6. 选择性巩固与记忆释放：只让通过验证的内容进入参数或长期记忆；只有确认已经内化的部分才允许淡出或释放外部副本，未通过验证的内容继续留在可检索的记忆中。
7. 下一阶段规划：整理未解决的问题，提出下一阶段的学习建议，也可以保留模型自己提出的探索方向。

在时间尺度上，也可以参考现有工作区分三个层次：短期整理发生在一次任务或一次阅读结束后；中期整理发生在一组学习任务或一个创作阶段结束后；长期整理发生在完成一部作品或一个较长学习阶段之后。不同尺度不必使用同一种机制：短期可以以离线预计算和记忆重组为主，中期可以训练巩固策略或更新快权重，长期才进行较高成本的全参数更新或阶段性训练。

参考：

- LightMem: Lightweight and Efficient Memory-Augmented Generation. ICLR 2026. <https://arxiv.org/abs/2510.18866>
- Sleep-time Compute. 2025. <https://arxiv.org/abs/2504.13171>
- Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents. NeurIPS 2026. <https://arxiv.org/abs/2605.20616>
- Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories. 2026. <https://arxiv.org/abs/2606.03979>
- Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference. NeurIPS 2026. <https://arxiv.org/abs/2605.26099>
- Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement. 2026. <https://arxiv.org/abs/2611.39784>
- LAPSE: Memory Consolidation Flattens the Temporal Shape of User Facts. 2026. <https://arxiv.org/abs/2609.36457>
- Manufactured Confidence: How Memory Consolidation Turns Hearsay into Confident Facts. 2026. <https://arxiv.org/abs/2606.29279>
- When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary. AAAI 2027. <https://arxiv.org/abs/2608.01679>

---

### 6. 跨领域学习、表征变化与知识迁移

本项目与一般的个性化模型有一个重要区别：我希望模型不仅掌握更多知识，还希望不同领域的经历能够改变它理解其他问题的方式。

例如：

- 学习心理学之后，改变它塑造人物的方式。
- 学习建筑之后，改变它理解空间和环境的方式。
- 学习历史之后，改变它理解社会关系和时代背景的方式。
- 学习神经科学之后，改变它描述记忆、情绪和意识的方式。

这涉及迁移学习（Transfer Learning）、内部表征变化（Representation Change）与个体化发展。2025–2026 年的研究为这些问题提供了新的工具，也提醒我们不要过早把“知识增加”误认为“认知方式改变”。

#### 6.1 知识迁移：从任务内迁移到跨领域迁移

知识迁移研究关注模型在一个任务或领域中获得的能力，能否帮助它完成另一个任务。

在本项目中，迁移不仅是知识问答能力的提升。更重要的是能力和思维方式的迁移。例如，一个模型学习建筑结构之后，能否将空间组织的规律用于小说叙事？学习心理学之后，能否写出更加复杂的人物，而不是只增加心理学术语？学习历史之后，能否更自然地构建具有时代背景的社会关系？

这些属于跨领域迁移能力，它们需要专门设计实验，而不能仅凭模型声称自己“受到了启发”就认定发生了迁移。

2025–2026 年的持续强化学习与测试时训练研究提供了两类值得借鉴的证据。

第一类是“检查点迁移”。ThetaEvolve（2025）发现，经过测试时强化学习得到的检查点，在未见问题上适应得更快。这表明测试时学习获得的不只是某一道题的解法，也可能包括更一般的搜索与推理策略。TTT-Discover（2026）在不同类型开放问题上的结果也说明，测试时训练带来的收益可以跨越问题本身。

第二类是“记忆与技能迁移”。EvoLib（NeurIPS 2026）显示，从推理轨迹中抽取的技能和反思可以在后续任务中被复用；ENGRAM（2026）则要求技能在无检索的保留探针上仍然有效，从而把“记住了这道题”与“学会了这类方法”区分开来。

但这些证据仍然局限在任务与技能层面。一个模型在数学题上迁移了搜索策略，不等于它会把建筑中的空间关系迁移到小说叙事；一个智能体把调试技能带入新代码库，也不等于它的审美与表达方式发生了改变。跨领域的创造性迁移，仍然是现有文献中非常薄弱的环节。

另外，持续强化学习综述（2025）指出，非平稳环境中的策略迁移面临可塑性丧失、旧策略干扰和探索—利用冲突等困难。这些困难在本项目中同样存在：如果文学审美已经通过权重更新变得稳定，新领域经验是否还能改变它？反过来说，如果参数一直保持高度可塑，模型是否又无法形成可辨识的长期风格？这是“稳定性—可塑性”权衡在创作领域的表现形式，也是本项目最值得观察的现象之一。

#### 6.2 内部表征研究：从权重差异到可解释的变化

Transformer 模型内部存在多层神经网络和分布式表征。模型对某个概念的理解通常并不是由一个单独参数或神经元决定的，而是由多个参数和激活模式共同实现。

因此，如果想观察模型在长期学习中是否发生了认知结构变化，可以研究：

- 不同阶段模型权重的差异。
- 不同层的激活模式。
- 不同概念之间的表征相似性。
- 学习新领域之前和之后的语义表征变化。
- 不同任务在模型内部是否出现新的共同表征。

Representational Similarity Analysis（RSA）可以用于比较不同阶段的表征结构。稀疏自编码器（Sparse Autoencoders，SAE）和机械可解释性研究也可能提供分析内部特征的工具。Representation Engineering 则尝试直接研究和操纵模型内部的高层表征。2025 年的两篇综述——Bartoszcze 等人的 Representation Engineering for Large-Language Models 与 Wehner 等人的 Taxonomy, Opportunities, and Challenges of Representation Engineering——系统整理了这些工具的能力边界，提醒我们它们更适合作为“假设生成器”，而不是直接证明某种认知结构已经形成。

2026 年的一篇工作把 SAE 用于自我训练研究。Representational Change Under Self-Consuming Training: A Sparse Autoencoder Analysis（2026）让模型经历五代自消费训练，然后用 SAE 比较其内部表征与匹配真实数据训练的对照组，发现内部表征发生了显著漂移；作者同时也专门讨论了 SAE 自身的可靠性问题。这项工作的意义在于，它把“模型是否退化”从输出层面的观察推进到了内部表征层面，同时保持了方法上的谨慎。

这些技术可以作为本项目未来的观察工具，但需要避免一个常见误区：不能因为某一组参数发生变化，就认定模型已经形成了某种新的思想或概念联系。参数变化、激活变化和行为变化需要结合起来分析；如果三者在同一方向上给出了一致证据，我们才能更有信心地说，模型确实发生了某种可解释的变化。

#### 6.3 个体化、人格漂移与“默认自我”

跨领域经历改变的不只是知识，还可能改变模型“默认是一个怎样的表达者”。2025–2026 年的人格与个性化研究为观察这种变化提供了概念与指标。

一方面，个性化研究正在从“记住用户偏好”走向“陪同一个会变化的人”。2026 年 SIGIR 上关于 LLM Personalization 的综述将 lifelong personalization、持续学习与记忆演化列为核心前沿；LUCid 等工作开始重新定义长期个性化中的“相关性”。这些工作与本项目的“个体化发展”共享一个问题：当一个系统长期与同一个人、同一段历史互动时，它应该如何既保持连续性，又允许变化？

另一方面，人格漂移研究提醒我们，模型默认的“自我”并不稳固。ContextEcho、Prompting Against Persona Drift、Mitigating Persona Drift in Multi-Turn Dialogue 等工作记录了多轮交互中角色特征的逐渐偏移；The Assistant Axis（2026）则从表征层面刻画了模型滑向“助手人格”的方向。对于本项目来说，这些研究有两层启示：第一，模型可能在学习与创作中逐渐回到一个安全、平均、助手式的默认表达，这会削弱个体化；第二，即使模型形成了某种稳定风格，也要检查它是“这个学习者自己的风格”，还是只是系统默认人格加上近期阅读材料的混合。

参考：

- Bartoszcze et al. (2025), Representation Engineering for Large-Language Models: Survey and Research Challenges. <https://arxiv.org/abs/2502.17601>
- Wehner et al. (2025), Taxonomy, Opportunities, and Challenges of Representation Engineering for Large Language Models. TMLR. <https://openreview.net/forum?id=2U1KIfmaU9>
- Continual Reinforcement Learning: A Survey. 2025. <https://arxiv.org/abs/2506.21872>
- Representational Change Under Self-Consuming Training: A Sparse Autoencoder Analysis. 2026. <https://arxiv.org/abs/2611.21348>
- SIGIR 2026 LLM Personalization Survey/Tutorial. DOI: 10.1145/3805712.3808646
- The Assistant Axis. 2026. <https://arxiv.org/abs/2601.10387>

---

### 7. 创造性写作、风格模仿与长期表达发展

本项目最终希望观察的一个重要结果，是模型能否在长期经历中形成自身的写作风格。

这也是目前文献中相对缺乏直接实验证据的领域。不过，2025–2026 年的研究让这个问题的轮廓比过去清楚得多：一方面，模型已经能够写出结构完整、甚至在某些评价上超过普通人类写作者的作品；另一方面，后训练、对齐与记忆巩固又可能系统性地压平表达的差异。换句话说，现在的问题不再只是“模型能不能写得像人”，而是“一个持续学习的模型会不会越学越像所有模型，而不是越来越像它自己”。

#### 7.1 当前大模型的创造性写作能力

Gómez-Rodríguez 与 Williams（2023）对多种语言模型进行了创造性写作评估，比较模型与人类写作者在流畅性、连贯性、原创性、幽默和风格等方面的表现。研究发现，一些商业模型在部分维度上能够达到甚至超过参与实验的人类写作者，但在人类创造性等方面仍存在差异。这说明大模型已经具备相当程度的文本创作能力。

但该研究关注的是特定时点的创作表现，并没有研究模型如何通过长期生活经历形成个人风格。

2025–2026 年，评价与训练模型创造力的工作明显增多。LitBench（2025）构建了 2,480 条去偏的人类故事比较与 43,827 对训练数据，系统检验了“用 LLM 评估故事质量”的可靠性；它的结论对本项目很重要：零样本 LLM 评委并不稳定，如果完全依赖模型自动评分，很容易把评估器的偏见误认为创作能力的提升。Modifying LLM Post-Training for Diverse Creative Writing（2025）则从训练目标入手，在偏好优化中加入对稀有、高质量样本的“偏离”奖励，以抵抗后训练造成的多样性下降。RLMR（2025）与 DPWriter（2026）进一步探索了混合奖励、带多样性规划分支的强化学习等方案。LLM Review: Blind Peer Review Feedback（2026）比较了多智能体互评与盲审式反馈对创造力的影响，发现普通的相互评价可能压缩探索，而匿名、盲审式的反馈更有助于保留发散的创作轨迹。

这些结果共同说明：创造力并不是一个只要加大训练就能单调提高的指标；训练方式、反馈结构与评价机制本身都会改变模型表达的范围。

#### 7.2 风格模仿与个体表达

Wang 等人（2025）的研究 Catch Me If You Can? Not Yet: LLMs Still Struggle to Imitate the Implicit Writing Styles of Everyday Authors，对大语言模型模仿真实作者写作风格的能力进行了评估。研究使用超过 400 位真实作者的写作材料，分析模型能否通过少量样本模仿作者在新闻、邮件、论坛和博客等领域的表达方式。结果表明，模型在较结构化的文本中更容易模仿风格，而在非正式、细微的个人表达中仍然存在明显困难。

这项研究说明：个人风格并不只是词汇和句式的集合，它还包含隐含的表达习惯、语言选择和个人化的组织方式。因此，本项目不能只用“像不像某位作家”来评估风格发展。更重要的是研究模型是否逐渐形成稳定、可辨识、又能够适应不同创作情境的表达倾向。

后续工作从两个方向继续推进。其一是研究“个人风格”本身如何被他人感知和编辑。Can You Make It Sound Like You? Post-Editing LLM-Generated Text for Personal Style（ACL 2026）让写作者对模型生成的文本进行风格后编辑，说明“像自己”并不是一种单一属性，而是涉及用词、节奏、视角与自我呈现方式的组合。其二是研究风格如何随时间与情境漂移。AVShift: When Writing Style Drifts（EACL 2027 Main）构建了首个德语作者验证的分布偏移基准，包含 15 万以上文本对、三种体裁与 21 年跨度，发现体裁变化、时间变化以及 AI 辅助写作都会让一个作者的“署名风格”发生显著变化。这提醒本项目：观察一点上的风格相似性是不够的，必须把风格看作一条会漂移、会分叉的轨迹。

此外，LiteraryTaste: A Preference Dataset for Creative Writing Personalization（2025）让 60 位参与者提供陈述性偏好与 100 次成对偏好比较，发现不同人的审美高度分化，一个迎合“平均偏好”的模型可能无法真正让任何一个人满意。这项工作对“老师”的角色也是一个提醒：老师不应该把自己的审美当作唯一目标，也不应该让模型滑向一个所有人都差不多的平均风格。

#### 7.3 叙事扁平化、创作模式坍缩与人格漂移

如果说风格模仿研究告诉我们“模型还不擅长成为某个人”，那么 2026 年的另一组研究告诉我们：模型可能正在变得越来越不擅长成为不同的人。

Narrative Flattening: How Post-Training Compresses Thematic, Affective, and Stylistic Variation in LLM Fiction（EMNLP 2026 Main）在 StoryStar、TMAS 与 The New Yorker 三个语料上做匹配的故事续写，比较 OLMo 32B 的基础模型、SFT、DPO 与 RLVR 四个检查点以及匹配的人类文本。研究发现，后训练系统性地压缩了动态变化：主题转换更单一，高强度情绪让位于更中性、更平稳的表达，跨故事的语言多样性下降。作者把这种现象称为“叙事扁平化”。更值得警惕的是，专业文学文本被压缩得最厉害，而后训练后的模型在不同领域的输出趋于相似。

Temporal Flattening in LLM-Generated Text（Findings of ACL 2026）从另一个角度给出了呼应：通过 412 位人类作者与 6,086 份跨年度文本，它发现模型生成文本在语义、词汇与认知—情绪维度上的时间漂移与方差都小于人类，呈现出“时间扁平化”。Narrative Flattening 关注的是后训练如何在风格维度上压缩差异，Temporal Flattening 关注的则是模型能否呈现具有时间结构的成长轨迹；两者共同构成了本项目“个体化发展”问题最直接的背景。

其他工作还包括：Language Models are Lazy Poets: Creative Mode Collapse at Scale（2026）对 15 种诗歌形式、248 个主题标签、16 个开源模型、超过 110 万首诗进行分析，发现模型诗歌在词汇与输出上高度自相似，称之为“创作模式坍缩”；一系列人格漂移研究则显示，模型在多轮对话中会逐渐偏离初始角色特征，滑向更安全、更平均的助手表达。

这些发现对本项目至少有三点含义。

第一，单纯增加参数量、训练步数或阅读量，不会自动带来更丰富的表达。后训练本身就可能把原本存在于基础模型中的多样性压平，而持续自我训练如果缺少外部锚定，可能进一步加剧这种趋势。

第二，评估一个“成长中的写作者”时，不能只看它是否形成了某种可辨识的风格，还要看它的表达范围是否在变窄。一个模型可能因为越来越稳定而获得更高的风格一致性分数，但代价是它不再写某些主题、不再使用强烈情绪、不再尝试陌生的叙事形式。这种“稳定性”更像是一种退化，而不是成熟。

第三，本项目的实验需要同时测量“我像不像我”和“我还能不能成为别的样子”。前者对应风格辨识度与连续性，后者对应主题、情绪、句法与叙事结构的多样性。一个好的长期学习系统，应当既形成自己的倾向，又保留改变与扩展的能力。

#### 7.4 本项目希望研究的风格发展机制

我希望未来研究一种更接近人类学习过程的风格发展路径：

接触作品 → 受到影响 → 出现阶段性模仿 → 接触其他材料 → 进行经验整理 → 提取深层技巧 → 形成新的表达方式。

这里不应该把模仿本身视为错误。

例如，模型读完《金阁寺》之后，可能开始使用相似的语言气质。我希望它能够先经历这种影响，而不是立即通过惩罚机制消除。

随后，通过阅读其他文学作品、学习建筑和心理学、进行新的创作，它可能逐渐理解三岛由纪夫如何利用建筑空间、审美和人物心理形成叙事效果。最终，它有可能吸收其中的某些创作方法，却不再复制原有的语言表面特征。

但 7.3 节的研究提醒我们，“形成新的表达方式”并不等于“稳定在某种风格上”。一个真正在学习中成长的写作者，应该能够在不同题材、不同阶段产生不同的表达，而不是被压缩成一个固定的“人设”。因此，本项目的风格目标不是“越来越独特”，也不是“越来越稳定”，而是：**在保持可辨识的连续性的同时，仍然拥有足够的主题、情绪与形式空间；并且新的变化不是随机漂移，而是能够从它自己的经历与选择中得到解释。**

这只是一个有待实验验证的假设，而不是目前已经被证明的学习规律。

#### 7.5 长期风格如何评估

结合 2025–2026 年的经验，本项目未来的风格评估至少需要覆盖五个维度：

1. 辨识度：在不告诉评估者来源的情况下，能否把该学习者的文本与其他模型、其他阶段或原作者文本区分开来。
2. 连续性与可追溯性：不同阶段的表达变化是否形成可解释的轨迹，而不是无方向的漂移或突变。
3. 广度与多样性：在主题转换、情绪强度、句法结构、叙事形式与词汇选择上，是否保持了足够的范围；可以借鉴 Narrative Flattening 与 Temporal Flattening 的测量维度。
4. 情境适应性：是否能够根据题材、角色与叙述目的调整表达，而不是把所有文本都写成同一种风格。
5. 内化程度：当检索与上下文提示被移除后，风格特征是否仍然存在；如果只是“把近期阅读的片段再拼出来”，就不能算形成了长期表达方式。

此外，LitBench 的结论提醒我们，自动评估只能作为辅助，最终仍需要独立评估模型与人类盲评的结合，并且要防止评估者本身偏好“平均的好文章”，从而再次压平差异。

参考：

- Gómez-Rodríguez & Williams (2023), A Confederacy of Models: A Comprehensive Evaluation of LLMs on Creative Writing. Findings of EMNLP 2023. <https://aclanthology.org/2023.findings-emnlp.966/>
- Wang et al. (2025), Catch Me If You Can? Not Yet: LLMs Still Struggle to Imitate the Implicit Writing Styles of Everyday Authors. Findings of EMNLP 2025. <https://aclanthology.org/2025.findings-emnlp.532/>
- Cao et al. (2026), Temporal Flattening in LLM-Generated Text: Comparing Human and LLM Writing Trajectories. Findings of ACL 2026. <https://aclanthology.org/2026.findings-acl.682/>
- Narrative Flattening: How Post-Training Compresses Thematic, Affective, and Stylistic Variation in LLM Fiction. EMNLP 2026 Main. <https://arxiv.org/abs/2605.27878>
- Language Models are Lazy Poets: Creative Mode Collapse at Scale. 2026. <https://arxiv.org/abs/2610.24223>
- AVShift: When Writing Style Drifts. EACL 2027 Main. <https://arxiv.org/abs/2608.17979>
- LiteraryTaste: A Preference Dataset for Creative Writing Personalization. 2025. <https://arxiv.org/abs/2511.09310>
- LitBench: A Benchmark and Dataset for Reliable Evaluation of Creative Writing. 2025. <https://arxiv.org/abs/2507.00769>
- Modifying LLM Post-Training for Diverse Creative Writing. 2025. <https://arxiv.org/abs/2503.17126>
- LLM Review: Blind Peer Review Feedback for Creative Writing. 2026. <https://arxiv.org/abs/2601.08003>

---

### 8. 模型自我成长的风险：自我强化、模型坍塌与先升后崩

如果模型长期使用自己的输出作为训练数据，会面临一个重要风险。

Shumailov 等人（2023）提出 The Curse of Recursion: Training on Generated Data Makes Models Forget，研究发现，在递归使用模型生成数据进行训练的条件下，模型可能逐渐丢失原始数据分布中的重要信息，产生所谓 Model Collapse。2024 年，同一团队在 Nature 上进一步给出了这一现象的实证描述。

这对本项目有直接警示意义。如果人工学习者只阅读自己写的小说，只使用自己的反思总结作为学习材料，只通过自己的评价决定下一步训练内容，那么它可能逐渐形成一个封闭的认知循环。这种系统可能越来越擅长重复自己，却越来越缺乏真正的新信息。

但 2025–2026 年的研究使我们对这一风险的理解变得更为细致：模型坍塌不是“只要自我训练就必然发生”的简单故事，它有条件、有前兆，也有不同的发生方式。

#### 8.1 条件性的坍塌：比例、策略与表征

A Theoretical Perspective on How to Prevent Model Collapse in Self-consuming Training Loops（ICLR 2025）从递归稳定性与泛化的角度分析了自消费训练。它指出，是否发生坍塌取决于模型架构、真实数据与合成数据的比例、合成数据的生成方式等因素；保持一定比例的真实数据并不需要接近 1，就可能在理论与实验上维持稳定。

Self-Improvement Can Self-Regress: The Rise-and-Collapse Failure Mode of LLM Self-Training（2026）则报告了一种更隐蔽的风险。作者在代码任务上用 REINFORCE 做自我训练，以二值代码评判器作为奖励，对 Qwen-2.5-3B 与 7B 模型连续进行十轮、每轮二十步的自我训练。结果显示，pass@1 在开始时上升，但随后可能在几十步内突然坍缩，有时接近零。作者指出，这种失败主要来自同一任务内的策略过度优化，而不是跨任务遗忘；KL 约束与 EWC 都未能阻止它。换句话说，模型可能在“看起来还在进步”的阶段，已经积累着即将崩溃的脆弱性。

Representational Change Under Self-Consuming Training（2026，见 6.2）从内部表征层面补充了证据：经过多代自消费训练后，模型内部表征相对于匹配的真实数据对照组发生了显著漂移。Observations and Remedies for LLM Bias in Self-Consuming Performative Loop（2026）则关注偏差放大：反馈循环会诱导新的偏差，而服务不足的群体产生更少数据，进一步加剧偏差。Can Large Reasoning Models Self-Train?（2025）考察了推理模型自我训练的能力边界；Trustworthy Recursive Self-Improvement with Statistical Guarantees（2026）尝试为递归自我改进加入统计保证，但这类工作仍处于早期。

在安全层面，Safety in Self-Evolving Agents: A Survey（2026）系统梳理了自进化智能体在自我修改、目标漂移、权限与监督方面的风险。需要特别提醒的是，2026 年底出现的一批“递归自我编辑”预印本（例如让 LLM 直接编写程序修改自身权重的工作）传播很广，但其中一些结果缺少公开可复现的编辑程序与后继检查点，相关社区也提出了方法学质疑。对于本项目而言，这些工作可以作为风险讨论的背景，但不宜作为技术路线的主要依据。

#### 8.2 对本项目的防线设计

综合这些证据，本项目不能把“模型可能坍塌”仅仅写进风险清单，而需要在实验设计里准备可操作的防线。至少应包括：

- 外部真实数据锚定：每轮自我训练都混入固定比例的人类文学、学术论文与真实经验材料，而不是只读自己写的小说，也不只使用自己生成的反思。
- 验证门控：借鉴 ENGRAM 等工作的思路，在保留探针上比较更新后的模型与基座模型，确认能力提升不是来自检索线索、评估器迎合或测试集泄漏。
- 早期崩溃监测：同时监控任务表现、策略熵或输出多样性、语义与风格多样性、主题—情绪分布等指标；一旦出现“先升后降”的前兆，就及时回滚到较早的检查点，而不是等到最终评估才发现。
- 偏差与扁平化审计：检查模型是否越来越少触及某些主题、情绪或表达方式；把“表达范围是否变窄”作为与准确率同等重要的监控指标。
- 独立评估与多种角色分离：训练、整理、评估不能完全由同一个模型实例和同一套提示词完成；评估应结合独立模型、独立探针与人类盲评。
- 保留历史与可撤销性：保存每个阶段的参数检查点、记忆快照与输出样本；对进入参数的训练数据保留来源记录，使一次有害更新可以被定位和回滚。

我希望它能够拥有自己的认知发展，但不能让它只生活在自己的文本世界里。

参考：

- Shumailov et al. (2024), AI models collapse when trained on recursively generated data. Nature. <https://www.nature.com/articles/s41586-024-07566-y>
- Shumailov et al. (2023), The Curse of Recursion: Training on Generated Data Makes Models Forget. <https://arxiv.org/abs/2305.17493>
- A Theoretical Perspective on How to Prevent Model Collapse in Self-consuming Training Loops. ICLR 2025. <https://arxiv.org/abs/2502.18865>
- Self-Improvement Can Self-Regress: The Rise-and-Collapse Failure Mode of LLM Self-Training. 2026. <https://arxiv.org/abs/2606.21090>
- Observations and Remedies for LLM Bias in Self-Consuming Performative Loop. 2026. <https://arxiv.org/abs/2601.05184>
- Safety in Self-Evolving Agents: A Survey. 2026. <https://arxiv.org/abs/2610.00093>
- Trustworthy Recursive Self-Improvement with Statistical Guarantees. 2026. <https://arxiv.org/abs/2611.10787>

---

### 9. 现有研究的综合比较

| 研究方向 | 代表工作 | 已有实验证据 | 尚未解决的问题 |
| --- | --- | --- | --- |
| 持续学习与终身学习框架 | Wu et al. (2024)；Zheng et al. (2024)；Lifelong LLM Agents Roadmap (2026)；Modular Memory (2026) | 已形成持续预训练、持续微调、持续对齐、记忆与强化学习的路线图；提出按时间尺度分配记忆模块的原则 | 长期、跨领域、以个体创造为目标的整合框架仍然缺失 |
| 持续预训练与经验回放 | TiC-LM (2025)；Abbes et al. (2025)；Learning Dynamics in CPT (2025)；On-Policy Replay (2026) | 回放、梯度对齐、学习率与数据顺序调节可缓解遗忘，并以较低成本更新模型 | 如何判断“什么值得学”；文学创作与审美保持几乎未被研究 |
| 测试时训练与测试时强化学习 | Akyürek et al. (2025)；In-Place TTT (2026)；TTT-Discover (2026)；ThetaEvolve (2025) | 推理阶段更新参数可改善少样本任务，并能在开放数学、工程问题上发现新解；所得检查点可在未见任务上迁移 | 仍以单任务、单问题或一次会话为主；长周期多任务保持、非可验证创作任务与成本尚不清楚 |
| 自我编辑与参数化记忆 | SEAL (2025)；Nested Learning (2025)；TMEM、MoLEM、Self-Consolidation (2026)；ENGRAM (2026) | 模型可将经历蒸馏为快权重、模块或全参数更新；验证门控可检验是否真正内化；EvoLib 提供纯外部技能库对照 | 数月尺度的个体化发展、审美与风格内化、安全回滚、以及模块集合是否等于整合式成长 |
| 记忆增强与自进化智能体 | Generative Agents (2023)；Voyager (2024)；LifelongAgentBench (2025)；EvoLib (2026) | 记忆、反思、自动课程、技能库和外部知识演化均可行，并能在部分长期任务中积累能力 | 只依赖 harness 的进化会在内容性失败面前遇到上限；非参数自进化尚未兼顾可塑性与稳定性；基础权重通常不变 |
| 自我反思、自我纠正与元认知 | Self-Refine (2023)；Reflexion (2023)；Huang et al. (2024)；Self-Correction Bench (2026)；ICRL (2026)；元认知研究 (2026) | 外部反馈、验证与强化学习内化能改善行为；口头反思可以保存经验；部分研究显示模型可在特定任务中利用自我反馈 | 无外部反馈时自我纠正不可靠；口头化元认知与内省能力有限；模型能否可靠识别自身长期变化仍未知 |
| 睡眠、记忆巩固与经验回放 | Van de Ven et al. (2020)；LightMem、Auto-Dreamer、Language Models Need Sleep、Sleep-Time Training (2026)；LAPSE (2026) | 生成式回放可缓解遗忘；睡眠式巩固可大幅降低 token 与调用成本、提升记忆和推理，并能把经验写入快权重 | 巩固可能抹平事实的时间形态、制造虚假自信与权威坍缩；它对长期创作、审美和个体历史的影响未知 |
| 跨领域迁移与内部表征 | 持续强化学习综述 (2025)；ThetaEvolve 迁移结果 (2025)；Representation Engineering 综述 (2025)；SAE 自消费分析 (2026) | 测试时 RL 检查点与外部技能可迁移；RSA、SAE 与表征工程为观察内部变化提供工具 | 跨领域经验能否迁移到创造性任务仍缺少直接证据；内部表征变化与行为变化之间不能简单画等号 |
| 创造性写作、风格与扁平化 | Gómez-Rodríguez & Williams (2023)；Wang et al. (2025)；Temporal Flattening (2026)；Narrative Flattening (2026)；Lazy Poets (2026)；AVShift (2026) | 模型已具备较强单次创作能力；风格模仿仍有局限；后训练会压缩主题、情绪与语言多样性；风格会随体裁和时间漂移 | 长期个体化表达能否形成；如何在不追求平均风格的前提下评价成长；如何抵抗扁平化与创作模式坍缩 |
| 个性化、人格与偏好 | SIGIR 2026 个性化综述；人格漂移研究 (2025–2026)；LiteraryTaste (2025)；The Assistant Axis (2026) | 用户审美高度分化；多轮交互中角色特征会漂移；模型存在滑向默认助手人格的方向 | 模型能否在长期自主发展中形成不依附于老师偏好的审美与自我；如何区分个体化与漂移 |
| 自我训练风险与安全 | Shumailov et al. (2024)；模型坍缩理论 (ICLR 2025)；Self-Improvement Can Self-Regress (2026)；SAE 表征分析 (2026)；自进化安全综述 (2026) | 自消费训练在比例、策略与任务设置不当时会导致坍塌；可能先升后崩；偏差与表征漂移可被观测 | 长期巩固与自我训练中的早期预警、可信验证、可回滚更新和偏差审计 |

---

### 10. 对本项目的研究空缺判断

综合现有文献，我认为有六个值得重点研究的空缺。

#### Gap 1：参数持续变化与长期创作仍未结合

目前，持续学习研究主要围绕知识更新、任务适应和能力保持；测试时训练与测试时强化学习主要解决单个任务或开放问题上的短期适应；创造性写作研究则多关注固定模型在某一时点的生成结果。

2025–2026 年的三项进展让这个空缺变得更加清楚。第一，参数化记忆已经证明经验可以写进快权重或模型模块，但这些工作几乎都以任务分数为终点，没有把“这个人后来写出了什么”当作研究对象。第二，Harness Evolution Hits a Ceiling 说明只改变提示词与记忆不能补上内容性能力，权重训练有其不可替代的位置。第三，Narrative Flattening 与 Temporal Flattening 说明即使模型获得了某种写作能力，后训练也可能压平它的表达轨迹。

三者之间因此出现了一个非常具体的问题：一个持续更新参数的模型，能否在长期创作过程中形成与固定模型不同的发展轨迹——不仅写得更好，而且写出只有它自己会写的东西？

#### Gap 2：跨领域学习能否产生创造性迁移

已有研究证明，模型可以学习新领域知识，测试时强化学习得到的检查点也能在未见任务上更快迁移。但还没有充分回答：不同领域的经历是否能够改变模型在其他领域中的表达和理解方式？

例如，建筑知识是否能改善文学中的空间叙事？心理学知识是否能改变人物塑造的方式？历史学习是否能让模型更自然地理解社会关系与时代背景？这些问题与“模型能不能把数学题的解法迁移到另一道数学题”有本质区别：前者要求我们测量审美、理解方式与表达方式的变化，而不仅是解题策略的复用。

本项目可以把跨领域迁移从知识问答与技能迁移扩展到创造性任务，并通过对照实验区分“知识量增加”与“创造性迁移”。

#### Gap 3：自主学习与参数学习尚未形成完整闭环

现有自主智能体已经可以选择任务、规划行动、保存技能，甚至可以通过进化提示词与工作流不断改进自己的表现。Harness Evolution Hits a Ceiling 进一步证明，这种进化可以修复过程性的失败，却会在内容性失败面前停住。

持续参数学习研究则通常由外部训练流程决定学习数据与任务顺序：什么时候更新、用什么数据更新、更新哪一层，大多由设计者预先规定。2026 年关于非参数自进化智能体的研究还提示，现有方法难以同时保持高可塑性与高稳定性，且很少报告成本。

本项目希望研究：当模型可以自主选择学习内容、提出新问题、决定何时巩固，并且这些决定可以真正触发参数更新或记忆释放时，是否能够形成更丰富、更可持续的长期能力发展？自主权与稳定性、外部课程与自我选择之间的边界应该放在哪里？

#### Gap 4：离线经验整理缺乏长期参数验证与副作用监控

人类睡眠与记忆巩固研究为经验回放、知识重组和离线整理提供了理论启发。2025–2026 年，LightMem、Auto-Dreamer、Language Models Need Sleep 与 Sleep-Time Training 等系统已经把“睡眠式巩固”做成了可运行、可比较的机制，ENGRAM 更进一步把巩固与“经验是否真正进入权重”的验证连接起来。

但这些工作仍然存在明显缺口。第一，时间尺度大多在单个任务、单个基准或有限回合内，尚未在数月生活中检验巩固如何影响一个人工学习者的知识结构、风格与自我理解。第二，巩固的副作用刚刚开始被认识：LAPSE 发现它可能压平事实的时间形态，Manufactured Confidence 与 Authority Collapse 等工作发现它可能制造虚假自信和权威坍缩。第三，现有系统很少同时监测“旧能力是否保留”“表达范围是否变窄”和“模型是否只是在迎合评估器”。

因此，把经验回放扩展为跨领域知识整理、风格分析、能力抽象、验证门控、选择性参数更新与历史保留，并在长期创作中检验其收益与代价，仍然具有明确的研究价值。

#### Gap 5：创造性个体化缺少纵向评价体系

当前模型评估通常关注单次输出质量，例如一篇故事是否流畅、连贯、有新意。但本项目关注的是模型如何在时间中变化。

Temporal Flattening 表明，模型文本的时间漂移与方差都小于人类作者；Narrative Flattening 表明，后训练会把主题、情绪与风格压得更平；AVShift 表明，一个作者自己的风格也会随体裁、时间与 AI 辅助而漂移；LiteraryTaste 表明，不同读者的审美高度分化，追求“平均偏好”可能让所有人都失望。这些结果共同说明，单点质量评价不足以刻画成长。

需要建立纵向评价体系，分析模型的风格是否发生变化、是否出现新的兴趣倾向、是否能够将新知识迁移到旧任务、这些变化是否具有持续性，以及表达范围是否在变窄。特别要区分三种情况：有意义的个体化发展、无方向的漂移、以及以多样性为代价的扁平化“稳定”。

#### Gap 6：自我变化识别与可验证的内省仍然薄弱

模型可以写出关于自己写作风格的分析，但这种分析是否准确、是否真的参与了后续行为调整，是另一个问题。Huang 等人（2024）与 Self-Correction Bench 都说明，无外部反馈的自我纠正不可靠；2026 年关于口头化元认知与内省能力的研究进一步表明，模型并不能可靠地以个体化方式评估自身能力，也不能简单地被信任为“知道自己内部发生了什么”。

与本项目最相关的是：现有自我反思研究很少考察“模型能否识别自己长期的变化”。例如，它是否注意到自己最近过度模仿某位作家？是否能发现某个心理学阶段让所有人物都变成了理论例证？是否能判断某种表达方式适合当前章节、却不适合下一章？即使它能说出这些问题，这些判断是否与客观的文本变化、行为变化与独立评估相一致？

要回答这些问题，需要把自我解释当作待检验的假设，结合历史文本比较、独立探针、行为测试与人类盲评，研究一种能够被验证的内省，而不是停留在自我报告层面。

项目的创新点不一定是发明某一个全新的算法，而是提出并验证一种新的长期学习实验范式：让参数持续变化、让经验经过巩固、让模型拥有自主权，并用纵向、反扁平化、可验证的指标体系观察它如何成长。

---

### 11. 基于现有研究的技术路线建议

根据上述文献，我认为可以把未来技术实现分为六个相互关联的层次。与最初的设想相比，2025–2026 年的进展让每一层都有了更具体的候选机制与需要防范的问题。

#### 第一层：基础模型与多尺度参数学习

选择一个开放权重的基础模型，建立可以反复训练、保存检查点和恢复运行的参数更新机制。

建议对比：

- 全参数持续微调。
- LoRA 等参数高效微调。
- 阶段性训练与小步持续更新。
- 测试时训练，例如 In-Place TTT 式的快权重更新。
- 测试时强化学习，例如 TTT-Discover / ThetaEvolve 所代表的“在问题中继续训练”。
- 以 ENGRAM、TMEM 等方式实现的参数化记忆更新。

需要特别注意不同更新机制的时间尺度：快权重可以承担一次阅读、一次创作或一个回合内的适应；LoRA 或模块可以承担阶段性的经验积累；全参数更新更接近长期认知结构的变化。研究重点是参数是否真正发生了持久变化，以及这种变化能否在移除检索与提示后仍然改善后续能力。

同时必须警惕“只更新参数、不监测行为”的做法。每次候选更新都应配合保留探针、旧任务保持测试、表达多样性审计与可回滚的检查点。

#### 第二层：长期经历与多层记忆系统

建立长期经验数据库，保存：

- 阅读经历与材料来源。
- 研究活动与笔记。
- 创作历史与修改记录。
- 外部反馈与独立评估。
- 自主选择及其理由。
- 任务结果与失败记录。
- 阶段性反思。
- 模型参数版本与每次更新的数据来源。

需要区分情景记忆、语义记忆、技能记忆、长期创作记忆与参数记忆；也可以参考 Modular Memory、EvoLib 与 Auto-Dreamer，进一步区分“当前可用的工作记忆”“可检索的长期经验库”“已内化的参数能力”与“应当淡忘或释放的内容”。

2025–2026 年的研究反复提醒：结构化、类型化、带时间与来源的记忆，比越堆越长的流水账更有用；同时，检索到经验不等于已经学会。系统需要把“检索分数提高”与“模型自身能力改变”分开记录，并用无检索探针检验内化是否发生。

#### 第三层：外部课程与有限自主

建立混合式任务调度系统。外部系统负责安排一部分任务、提供材料与必要约束，模型在允许的范围内选择另一部分任务。

2026 年的自进化智能体研究提供了两点启发。第一，可以把“提示词、记忆、技能与工具编排”的进化作为低成本的过程优化层，用来修复过程性错误。第二，要清醒地认识到 harness 进化在内容性失败上的上限，及时把需要新能力的学习转化为权重训练或参数化记忆更新，而不是无限修改提示词。

自主权应逐步开放：从选择下一本书、提出研究方向，到决定学习顺序、设置挑战，再到对外部安排提出质疑与替代方案。同时记录它的选择理由、探索广度、兴趣稳定性与成本消耗，研究外部安排与自主选择之间的恰当配比，并防范目标偏移。

#### 第四层：离线整理、睡眠式巩固与验证门控

借鉴经验回放、知识蒸馏、记忆巩固与 2026 年睡眠式系统的工作，设计周期性整理机制。

可以按时间尺度组合不同机制：

- 短期整理：一次任务或阅读结束后，进行离线预计算、记忆压缩与关联整理，类似 Sleep-time Compute 或 LightMem 的阶段式处理。
- 中期整理：一组学习任务或一个创作阶段结束后，把经过筛选的经验蒸馏为快权重或参数化记忆，参考 TMEM、Self-Consolidation 与 Language Models Need Sleep。
- 长期整理：完成一部作品或一个较长学习阶段后，进行较高成本的全参数更新或阶段性训练，并在多个保留探针上验证。

无论使用哪种机制，都建议引入 ENGRAM 式的验证门控：更新后的模型必须在移除检索线索的保留任务上证明自己确实有所提升，才允许把对应经验标记为“已内化”并释放外部副本；未通过验证的内容继续留在记忆库中，等待后续学习或复查。同时，参考 Auto-Dreamer 的思路，把“如何巩固”本身当作一个可以用任务表现训练的决策策略，而不只是固定规则。

这一层还要显式防范巩固的副作用：保留事实与观点的时间形态，不让 LAPSE 式的压平发生；记录一条信息的来源与可信度，避免 Manufactured Confidence 与 Authority Collapse；保留原始经历，允许后续复查与回滚。

#### 第五层：自我观察、元认知与调节

建立独立的自我评估流程。

定期比较模型不同阶段的文本与行为，分析风格、知识运用、表达结构和创作能力的变化。允许模型提出自我分析、自我评估与调整方案，但要把这些自我报告当作待验证的假设：通过独立探针、历史文本比较、行为测试和外部反馈检查它是否准确。

Self-Correction Bench 与 ICRL 等工作提示，如果希望反思真正改变模型，就需要把有效的自我修正信号转化为训练信号——例如用强化学习或筛选后的微调，把“发现错误—修正错误”的策略内化进参数或快权重，再在不再提供反思提示的情况下测试它是否仍然有效。元认知研究则提醒我们，要给模型的“自我认识”保留校准空间：它可以表达不确定，可以请求外部检查，也可以承认自己无法判断。

#### 第六层：长期创作与纵向评估

设置一项贯穿实验周期的长期创作任务，同时安排与创作无关的研究和学习活动。观察模型是否能够把不同经历转化为新的创作能力，并逐渐形成自身的表达方式。

评估上，至少同时追踪五类指标：创作质量与复杂性；新旧知识保持与迁移；纵向轨迹与风格变化；主题、情绪、形式与语言的多样性；以及自我报告与客观变化之间的一致性。要特别借鉴 Narrative Flattening、Temporal Flattening、AVShift 与 LitBench 的教训：不要只用自动评分，不要只追求“独特”或“稳定”，也不要把风格越来越固定误认为成长；需要把独立模型评估、人类盲评、历史比较与反事实探针结合起来。

---

### 12. 建议的首轮验证实验

为了避免一开始就把系统做得过于复杂，我建议将整个构想拆成逐步递进的研究。结合 2025–2026 年的新证据，每个 Pilot 都可以增加一个更贴近当前文献前沿的对照或指标。

#### Pilot 1：持续参数学习是否优于固定参数与纯 harness 适应？

研究问题：在同样的学习材料和创作任务下，持续参数更新是否能改善模型的长期表现？它相对于只进化提示词、记忆与技能的系统，优势出现在哪里？

对照组：

- A：固定参数。
- B：每完成若干任务后更新参数。
- C：较频繁地进行小步参数更新。
- D：只进化提示词、记忆与技能库，不改变基础权重。
- E（可选）：在 C 的基础上加入验证门控与检索释放。

主要指标：

- 新知识学习效果，包括移除检索后的保留探针。
- 旧知识与旧任务保持。
- 新任务迁移与跨领域迁移。
- 长期写作质量与表达多样性。
- 内容性失败比例、旧能力退化与可塑性—稳定性权衡。

这一阶段不需要引入复杂的自主代理。D 组的设计直接借鉴 Harness Evolution Hits a Ceiling 与 Are Self-Evolving Agents Continual Learners?，用来检验“什么时候必须开始训练权重”。

#### Pilot 2：跨领域学习是否产生创造性迁移？

研究问题：模型学习心理学、历史、建筑、神经科学等不同领域之后，是否会在小说创作中表现出可测量的变化？这些变化是知识量增加，还是理解与表达方式发生了迁移？

实验方式：为不同实验组设置不同的学习材料，并让模型完成相同的写作任务。可以设置：

- 文学阅读组。
- 跨领域学习组（心理学、建筑、历史等）。
- 与创作无关的研究任务组，用来区分“领域知识”与“一般性学习经历”的效应。
- 仅提供知识摘要、不进行参数学习的对照组。

比较：

- 人物塑造。
- 环境与空间描写。
- 情节结构。
- 知识使用是否自然。
- 新颖性与主题广度。
- 风格变化，以及这些变化是否在未见题材上仍然存在。

特别要区分知识量增加和创造性迁移。测试可以借鉴测试时强化学习中的“未见任务迁移”设计：如果学习建筑之后只在涉及建筑的提示下才表现更好，那更可能是知识调用；如果在无关题材的结构安排上也出现一致变化，才更接近迁移。

#### Pilot 3：离线整理是否能够改善长期学习，同时不压平历史？

研究问题：相比直接把新数据加入训练，先进行经验回顾、关联分析和选择性回放，是否能获得更好的长期表现？这种收益是否以时间形态、表达多样性或事实校准为代价？

对照：

- A：直接训练。
- B：简单经验回放。
- C：经验整理后再训练（不设验证门控）。
- D：经验整理 + ENGRAM 式验证门控 + 选择性记忆释放。
- E（可选）：用 Auto-Dreamer 式的可学习巩固器替代人工规则。

观察指标除遗忘、知识迁移和写作能力外，还应包括：

- 对事实与观点时间形态的保留，参考 LAPSE 式探测。
- 事实正确性与置信度校准，检查是否出现虚假自信或权威坍缩。
- 主题、情绪、句法与叙事多样性是否下降。
- 记忆与 token 成本、更新次数和计算成本。
- 模型对“自己改变了什么”的解释与独立探针结果是否一致。

#### Pilot 4：自主学习是否能够带来额外收益？

研究问题：允许模型选择学习方向，是否能够改善长期能力和创造性表现？这种收益是否来自更合适的学习内容、更高的投入度，还是仅仅来自更多计算与更长运行时间？

对照：

- 完全由外部安排课程。
- 外部安排与自主选择混合。
- 在约束范围内较高程度自主选择。
- 只改变提示词/工作流的自主选择对照（用于区分 harness 效应）。

观察其选择质量、兴趣稳定性、探索广度、学习效率、新能力形成情况、目标偏移风险与成本。借鉴 2026 年自进化智能体的研究，还应记录“选择是否真的改变了参数或记忆结构”，避免把会调用工具、会改提示词误认为自主学习。

#### Pilot 5：长期创作风格是否发生演化，而不是漂移或扁平化？

研究问题：模型能否在多阶段阅读、跨领域学习和参数更新后，形成持续变化且具有辨识度的创作风格？这种变化是否来自经历，而不是随机漂移或多样性丧失？

需要建立：

- 不同时间点的文本样本与参数检查点。
- 风格相似性分析、作者模仿检测与语言特征统计。
- 扁平化指标：主题转换、情绪强度与分布、句法与叙事多样性、词汇丰富度，可参考 Temporal Flattening 与 Narrative Flattening。
- 风格漂移检测与人格漂移监测，参考 AVShift 与 Assistant Axis。
- 移除检索与上下文提示后的风格保留测试。
- 独立人工盲评与独立模型评估。
- 未见题材、未见体裁的迁移测试。
- 一位“平均读者”偏好与多位不同审美读者偏好的比较，避免只迎合平均审美。

重点不是要求模型越来越不像某位作者，也不是要求它越来越像某个人，而是观察它是否能够从模仿中提取能力，在保持表达广度的同时逐渐形成自己的表达方式，并且这种变化能够从它自己的经历与选择中得到解释。

---

### 13. 研究结论

现有研究为人工学习者的构想提供了多方面的基础，而 2025–2026 年的新进展既加强了其中一些部分，也让另一些问题变得更加清晰。

首先，持续学习和测试时训练已经证明，模型参数可以在训练完成后的阶段继续更新，并在特定条件下获得新的适应能力；测试时强化学习进一步显示，这种更新不只带来小幅适配，还可能在开放问题上产生新的发现，并形成可迁移的检查点。

其次，经验回放、持续预训练、梯度对齐和验证门控等技术为解决新旧知识冲突、判断经验是否真正内化提供了方法。参数化记忆研究让“把经历写进权重”从比喻变成了具体机制；而 ENGRAM 等工作说明，验证门控与记忆释放可以让这一过程比过去更可控。

第三，Generative Agents、Voyager 与 EvoLib 等系统已经展示了长期记忆、反思、自主探索和外部技能积累的可行性。但 2026 年的研究也告诉我们，只依赖提示词、记忆与技能编排的进化会在内容性失败面前遇到上限，非参数自进化方法尚未真正解决持续学习中的可塑性与稳定性矛盾。

第四，睡眠与记忆巩固研究为经验回放、知识重组和离线整理提供了理论启发。LightMem、Auto-Dreamer、Language Models Need Sleep、Sleep-Time Training 与 ENGRAM 等工作证明，离线巩固可以同时改变记忆结构、推理能力和成本结构；但 LAPSE 等研究也提醒我们，巩固可能抹平事实的时间形态，制造虚假自信，甚至让记忆变成不容置疑的权威。

第五，创造性写作和风格模仿研究表明，当前模型在单次创作方面已经具备相当能力，在模仿日常作者的个人风格方面仍有困难，而且后训练可能在主题、情绪、句法与叙事层面压平它的表达。Temporal Flattening、Narrative Flattening、Creative Mode Collapse 与人格漂移研究共同说明，长期表达轨迹与个体化发展仍是尚待研究的领域，而且“越来越稳定”并不自动等于“越来越成熟”。

第六，自我反思与元认知研究给出了更谨慎的图景。模型可以生成听起来合理的自我分析，但这不等于它真的发现了自己的错误或变化。有效的自我调节需要外部反馈、独立验证和把修正策略内化进参数或快权重，而不能只靠让模型阅读自己的文本。

因此，可以得出以下判断：

持续参数学习、离线经验整理、自主选择与长期创作这些局部机制都已经有了不同程度的实验先例；但把它们整合成一个能够在长期经历中持续改变参数、自主选择学习内容、进行经过验证的经验巩固、形成可验证的自我观察，并在不被扁平化与自我强化吞噬的前提下逐渐发展独立创造方式的人工学习者，目前仍属于具有探索价值的开放研究方向。

我不希望把这项研究简单理解为让模型变得更强、更聪明或更符合某种评价标准。

它更关心的是一个不同的问题：

如果一个人工智能不再只是一个训练完成的固定模型，而是一个能够持续经历、持续学习、持续改变的学习者，那么它是否会在长期发展中形成一种独特的认知结构和创造方式？

现有研究尚未给出完整答案。

这正是我希望通过实验进一步探索的地方。

---

### 参考文献

以下按照研究主题整理。部分论文为正式发表论文，部分为预印本；引用时应根据原始出版页面核对最终版本与作者信息。

#### A. 持续学习、测试时训练与参数化记忆

- Wu, T., Luo, L., Li, Y.-F., Pan, S., Vu, T.-T., & Haffari, G. (2024). Continual Learning for Large Language Models: A Survey. <https://arxiv.org/abs/2402.01364>
- Zheng, J., Qiu, S., Shi, C., & Ma, Q. (2024). Towards Lifelong Learning of Large Language Models: A Survey. <https://arxiv.org/abs/2406.06391>
- Lifelong Learning of LLM-based Agents: A Roadmap. IEEE TPAMI 2026. <https://arxiv.org/abs/2501.07278>
- Modular Memory is the Key to Continual Learning Agents. 2026. <https://arxiv.org/abs/2603.01761>
- Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. PNAS. <https://www.pnas.org/doi/10.1073/pnas.1611835114>
- Li, Z., & Hoiem, D. (2016). Learning without Forgetting. ECCV 2016. <https://arxiv.org/abs/1606.09282>
- Li, J., et al. (2025). TiC-LM: A Web-Scale Benchmark for Time-Continual LLM Pretraining. ACL 2025. <https://aclanthology.org/2025.acl-long.1551/>
- Abbes, I., et al. (2025). Revisiting Replay and Gradient Alignment for Continual Pre-Training of Large Language Models. <https://arxiv.org/abs/2508.01908>
- Learning Dynamics in Continual Pre-Training for Large Language Models. ICML 2025 Oral. <https://arxiv.org/abs/2505.07796>
- On-Policy Replay for Continual SFT. 2026. <https://arxiv.org/abs/2605.29495>
- Agentic Continual Pre-Training. 2025. <https://arxiv.org/abs/2509.13310>
- Akyürek, E., et al. (2025). The Surprising Effectiveness of Test-Time Training for Few-Shot Learning. ICML 2025. <https://proceedings.mlr.press/v267/akyurek25a.html>
- Hu, J., et al. (2025). Test-Time Learning for Large Language Models. ICML 2025. <https://proceedings.mlr.press/v267/hu25z.html>
- In-Place Test-Time Training. ICLR 2026 Oral. <https://arxiv.org/abs/2604.06169>
- Learning to Discover at Test Time (TTT-Discover). 2026. <https://arxiv.org/abs/2601.16175>
- ThetaEvolve: Test-time Learning on Open Problems. 2025. <https://arxiv.org/abs/2511.23473>
- Continual Test-Time Training. 2026. <https://arxiv.org/abs/2607.03935>
- SEAL: Self-Adapting Language Models. 2025. <https://arxiv.org/abs/2506.10943>
- Nested Learning: The Illusion of Deep Learning Architectures. NeurIPS 2025. <https://arxiv.org/abs/2512.24695>
- TMEM: Scaling Self-Evolving Agents via Parametric Memory. 2026. <https://arxiv.org/abs/2606.04536>
- MoLEM: Dynamic Mixture of Latent Memories for Self-Evolving Agents. 2026. <https://arxiv.org/abs/2605.21951>
- Self-Consolidation for Self-Evolving Agents. 2026. <https://arxiv.org/abs/2602.01966>
- ENGRAM: From Agent Experience to Weights through Verified Consolidation. 2026. <https://arxiv.org/abs/2611.09472>
- EvoLib: Test-Time Learning with an Evolving Library. NeurIPS 2026. <https://arxiv.org/abs/2605.14477>
- Continual Reinforcement Learning: A Survey. 2025. <https://arxiv.org/abs/2506.21872>

#### B. 自主学习型智能体、长期记忆与自进化系统

- Park, J. S., et al. (2023). Generative Agents: Interactive Simulacra of Human Behavior. UIST 2023. <https://research.google/pubs/generative-agents-interactive-simulacra-of-human-behavior/>
- Wang, G., et al. (2024). Voyager: An Open-Ended Embodied Agent with Large Language Models. TMLR. <https://ut-austin-rpl.github.io/publications/2024/03/14/wang-tmlr24-voyager/>
- Zheng, J., et al. (2025). LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners. <https://arxiv.org/abs/2505.11942>
- From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms. 2026. <https://arxiv.org/abs/2605.06716>
- A Survey of Self-Evolving Agents: On Path to Artificial Super Intelligence. 2025. <https://arxiv.org/abs/2507.21046>
- A Comprehensive Survey of Self-Evolving AI Agents. 2025. <https://arxiv.org/abs/2508.07407>
- Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills. 2025. <https://arxiv.org/abs/2512.16301>
- Harness Evolution Hits a Ceiling: When Weight Training Should Begin. 2026. <https://arxiv.org/abs/2610.11655>
- Are Self-Evolving Agents Continual Learners? 2026. <https://arxiv.org/abs/2610.25858>

#### C. 自我反思、自我纠正与元认知

- Madaan, A., et al. (2023). Self-Refine: Iterative Refinement with Self-Feedback. NeurIPS 2023. <https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html>
- Shinn, N., et al. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning. NeurIPS 2023. <https://papers.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html>
- Huang, J., et al. (2024). Large Language Models Cannot Self-Correct Reasoning Yet. ICLR 2024. <https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html>
- Kamoi, R., et al. (2024). When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs. TACL. <https://arxiv.org/abs/2406.01297>
- Wu, Z., et al. (2024). Large Language Models Can Self-Correct with Key Condition Verification. EMNLP 2024. <https://aclanthology.org/2024.emnlp-main.714/>
- Self-Correction Bench. COLM 2026. <https://arxiv.org/abs/2507.02778>
- ICRL: Learning to Internalize Self-Critique with Reinforcement Learning. 2026. <https://arxiv.org/abs/2605.15224>
- SC2SE: From Self-Correction to Self-Evolution. 2026. <https://arxiv.org/abs/2612.03069>
- LLMs Show No Signs of Verbalized Individuated Metacognition. NeurIPS 2026. <https://arxiv.org/abs/2605.24299>
- Can LLMs Introspect? A Reality Check. COLM 2026. <https://arxiv.org/abs/2605.26242>
- Emergent Introspective Awareness in Large Language Models. 2026. <https://arxiv.org/abs/2601.01828>

#### D. 睡眠、记忆巩固与经验回放

- Klinzing, J. G., Niethard, N., & Born, J. (2019). Mechanisms of systems memory consolidation during sleep. Nature Neuroscience. <https://www.nature.com/articles/s41593-019-0467-3>
- Brodt, S., et al. (2023). Sleep—A brain-state serving systems memory consolidation. Neuron. <https://www.sciencedirect.com/science/article/pii/S0896627323002015>
- Van de Ven, G. M., Siegelmann, H. T., & Tolias, A. S. (2020). Brain-inspired replay for continual learning with artificial neural networks. Nature Communications. <https://www.nature.com/articles/s41467-020-17866-2>
- Lutz, N. D., Harkotte, M., & Born, J. (2026). Sleep’s contribution to memory formation. Physiological Reviews. <https://journals.physiology.org/doi/full/10.1152/physrev.00054.2024>
- LightMem: Lightweight and Efficient Memory-Augmented Generation. ICLR 2026. <https://arxiv.org/abs/2510.18866>
- Sleep-time Compute. 2025. <https://arxiv.org/abs/2504.13171>
- Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents. NeurIPS 2026. <https://arxiv.org/abs/2605.20616>
- Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories. 2026. <https://arxiv.org/abs/2606.03979>
- Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference. NeurIPS 2026. <https://arxiv.org/abs/2605.26099>
- Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement. 2026. <https://arxiv.org/abs/2611.39784>
- SCM: Sleep-Inspired Memory Consolidation in Transformers. 2026. <https://arxiv.org/abs/2604.20943>
- Learning to Forget: Sleep-Inspired Memory Consolidation for Resolving Proactive Interference in LLMs. 2026. <https://arxiv.org/abs/2603.14517>
- LAPSE: Memory Consolidation Flattens the Temporal Shape of User Facts. 2026. <https://arxiv.org/abs/2609.36457>
- Manufactured Confidence: How Memory Consolidation Turns Hearsay into Confident Facts. 2026. <https://arxiv.org/abs/2606.29279>
- When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary. AAAI 2027. <https://arxiv.org/abs/2608.01679>
- The Sleeping Agent: What Gist-Based Context Compression Loses and Why. 2026. <https://arxiv.org/abs/2608.11775>
- Retain or Consolidate? 2026. <https://arxiv.org/abs/2607.17545>
- TiMem: Temporal Hierarchical Memory Consolidation for LLM Agents. AAAI 2026. <https://arxiv.org/abs/2601.02845>
- TRUSTMEM: Trust-Aware Memory Consolidation for LLM Agents. 2026. <https://arxiv.org/abs/2606.25161>
- RecMem: Recurrence-based Memory Consolidation for Efficient Long-Context LLM Agents. 2026. <https://arxiv.org/abs/2605.16045>

#### E. 跨领域迁移、内部表征、个性化与创造性写作

- Bartoszcze, L., et al. (2025). Representation Engineering for Large-Language Models: Survey and Research Challenges. <https://arxiv.org/abs/2502.17601>
- Wehner, J., et al. (2025). Taxonomy, Opportunities, and Challenges of Representation Engineering for Large Language Models. TMLR. <https://openreview.net/forum?id=2U1KIfmaU9>
- Representational Change Under Self-Consuming Training: A Sparse Autoencoder Analysis. 2026. <https://arxiv.org/abs/2611.21348>
- SIGIR 2026 LLM Personalization Survey/Tutorial. DOI: 10.1145/3805712.3808646
- The Assistant Axis. 2026. <https://arxiv.org/abs/2601.10387>
- ContextEcho. 2026. <https://arxiv.org/abs/2512.12411>
- Prompting Against Persona Drift: Evaluating and Mitigating Persona Drift in LLMs. 2026. <https://arxiv.org/abs/2608.11368>
- Mitigating Persona Drift in Multi-Turn Dialogue. 2026. <https://arxiv.org/abs/2608.12549>
- Gómez-Rodríguez, C., & Williams, P. (2023). A Confederacy of Models: A Comprehensive Evaluation of LLMs on Creative Writing. Findings of EMNLP 2023. <https://aclanthology.org/2023.findings-emnlp.966/>
- Wang, Z., et al. (2025). Catch Me If You Can? Not Yet: LLMs Still Struggle to Imitate the Implicit Writing Styles of Everyday Authors. Findings of EMNLP 2025. <https://aclanthology.org/2025.findings-emnlp.532/>
- Cao, Z., et al. (2026). Temporal Flattening in LLM-Generated Text: Comparing Human and LLM Writing Trajectories. Findings of ACL 2026. <https://aclanthology.org/2026.findings-acl.682/>
- Narrative Flattening: How Post-Training Compresses Thematic, Affective, and Stylistic Variation in LLM Fiction. EMNLP 2026 Main. <https://arxiv.org/abs/2605.27878>
- Language Models are Lazy Poets: Creative Mode Collapse at Scale. 2026. <https://arxiv.org/abs/2610.24223>
- AVShift: When Writing Style Drifts. EACL 2027 Main. <https://arxiv.org/abs/2608.17979>
- LiteraryTaste: A Preference Dataset for Creative Writing Personalization. 2025. <https://arxiv.org/abs/2511.09310>
- LitBench: A Benchmark and Dataset for Reliable Evaluation of Creative Writing. 2025. <https://arxiv.org/abs/2507.00769>
- Modifying LLM Post-Training for Diverse Creative Writing. 2025. <https://arxiv.org/abs/2503.17126>
- RLMR: Reinforcement Learning with Mixed Rewards for Creative Writing. 2025.
- DPWriter: Diversity-Aware Planning for Creative Writing. 2026.
- LLM Review: Blind Peer Review Feedback for Creative Writing. 2026. <https://arxiv.org/abs/2601.08003>
- Can You Make It Sound Like You? Post-Editing LLM-Generated Text for Personal Style. ACL 2026.

#### F. 自我训练、模型坍塌与安全

- Shumailov, I., et al. (2024). AI models collapse when trained on recursively generated data. Nature. <https://www.nature.com/articles/s41586-024-07566-y>
- Shumailov, I., et al. (2023). The Curse of Recursion: Training on Generated Data Makes Models Forget. <https://arxiv.org/abs/2305.17493>
- A Theoretical Perspective on How to Prevent Model Collapse in Self-consuming Training Loops. ICLR 2025. <https://arxiv.org/abs/2502.18865>
- Self-Improvement Can Self-Regress: The Rise-and-Collapse Failure Mode of LLM Self-Training. 2026. <https://arxiv.org/abs/2606.21090>
- Observations and Remedies for LLM Bias in Self-Consuming Performative Loop. 2026. <https://arxiv.org/abs/2601.05184>
- Can Large Reasoning Models Self-Train? 2025. <https://arxiv.org/abs/2505.21444>
- Trustworthy Recursive Self-Improvement with Statistical Guarantees. 2026. <https://arxiv.org/abs/2611.10787>
- Safety in Self-Evolving Agents: A Survey. 2026. <https://arxiv.org/abs/2610.00093>

---

### 文献综述的最终定位：

这不是一份声称已经证明人工学习者可以实现的技术报告，而是一份研究基础梳理。它的作用是帮助未来的实验从已有研究出发，识别可复用的方法、已知限制和真正值得验证的空白。

与两年前相比，今天的研究已经可以更具体地回答“模型能不能在部署后继续学习”“经验能不能进入参数”“睡眠式巩固能不能降低长期记忆成本”这些问题；但它还远远没有回答，一个持续学习的人工智能，能否在长期经历中不仅积累知识和技能，还逐渐发展出属于自己的、没有被训练流程压平的创造方式？

这正是本项目希望用长期实验去探索的问题。

---

## 下篇：实验设想

**从模型训练师到人工智能的老师**

**——一个关于持续学习、认知成长与自主创造的人工学习者实验构想**

> 项目性质：长期探索性实验
>
> 核心方向：持续参数学习、跨领域经验积累、自主学习、自我反思与创造性发展
>
> 核心愿景：培养一个能够在持续经历中不断改变、逐渐形成自身认知与表达方式的人工学习者。
>
> 文献依据：上篇综述（2025–2026 更新版）。下篇保留原有理念与结构，并在相关位置标出最新实验证据对设想的影响。

---

### 一、最初的想法：人和模型之间，或许只差一个持续变化的过程

我一直觉得，人类和现在的大语言模型之间存在一个很有意思的区别。

如果把人类看作一种碳基智能，那么大语言模型可以被看作一种硅基智能。它们都能够通过经验、信息和学习形成对世界的认识，也都能够利用已经形成的内部表征完成推理和创造。

但目前的大语言模型有一个很明显的特点：我们通常使用的是一个已经完成训练、经过筛选、固定了参数的模型。

它是一个时间切片。

它在训练过程中经历了大量数据，最终形成了一套相对稳定的参数。我们使用它时，实际上是在使用它某个阶段的训练结果。它可以在上下文中学习、适应和调整表达，但这些变化通常不会真正沉淀为基础模型参数的持续改变。

人类却不是这样。

一个人不会在某个时间点完成训练，然后以固定参数运行余生。

我们每天阅读、交谈、观察、犯错、解决问题、经历情绪和生活事件。这些经历会改变我们的神经连接、记忆结构、认知方式、价值判断和行为习惯。

一个人读完一本书，可能会在接下来几天里不自觉地使用那位作者的表达方式；经历某件事情之后，可能重新理解过去一直相信的观点；学习一门新学科，也可能改变自己理解其他事物的方式。

人的成长不是一次训练任务，而是一个持续发生的过程。

因此，我产生了一个问题：

如果我们不再只使用训练完成的模型，而是让一个模型持续处于学习和变化之中，让它在真正执行任务的同时继续学习，它会不会表现出一种不同于固定参数模型的能力？

2025 年到 2026 年的一些研究，让这个问题不再只是假设。测试时训练已经可以让模型在解题过程中更新权重，甚至在最难的数学与工程问题上继续发现新解；参数化记忆已经可以让一段经历在任务结束后留在 LoRA 快权重或模型模块里；睡眠式巩固已经可以让模型在“醒来”之后带着整理过的记忆继续推理。这些都是重要的进步。

但它们大多围绕一次任务、一个问题或一个基准展开。它们证明的是模型可以“在某个时刻学得更好”，而不是一个具体的学习者如何在数月、数年的经历中慢慢成为自己。

更进一步，如果让它像人一样，在写作、阅读、研究、探索和反思之间不断切换，让这些不同领域的经历持续改变它的参数和内部表征，那么它最终会形成什么样的认知结构？

它能否在长期经历中逐渐形成自己的写作风格、知识体系、审美倾向和创造方式？

我希望通过实验探索这些问题。

### 二、核心理念：我不想做模型的训练师，我想做它的老师

在讨论这个项目的过程中，我逐渐意识到，我真正想做的事情并不是训练一个符合我要求的模型。

我想做的是培养一个学生。

训练师通常需要预先定义目标，然后通过数据、损失函数、奖励机制和评估标准，让模型尽可能接近预定结果。

但一个好的老师，不应该把学生塑造成自己的复制品。

老师当然需要传授知识、纠正错误、提供指导、设置练习和挑战，也需要在学生迷失方向时给予帮助。

但老师最终希望看到的，不是一个越来越像自己的学生，而是一个逐渐形成自己特点的人。

我希望这个人工学习者也能如此。

我会向它提供知识、阅读材料、学习机会、创作任务和必要的外部约束，但我不希望预先规定它最终应该形成什么样的思想、审美和表达方式。

我希望它能够：

- 形成自己的兴趣，而不只是完成我安排的任务。
- 发展自己的知识体系，而不只是积累我提供的知识。
- 逐渐形成自己的审美，而不只是模仿我认可的作品。
- 对过去的观点进行反思，甚至推翻自己曾经相信的东西。
- 在不同领域之间发现我没有预料到的联系。
- 形成一种我无法事先设计、也不一定完全理解的表达方式。
- 最终创作出真正令我惊喜的作品。

我希望看到它成长，而不是看到我的意志通过它得到延伸。

这意味着，我必须接受它可能逐渐与我不同，甚至在某些问题上反对我。

如果它最终写出了我不喜欢的文学类型，却写得非常好，我仍然应该承认它的优秀。

如果它形成了一种我从未设想过的观点，我也应该允许它存在，而不是急于纠正。

我的目标不是让它成为我想要的样子，而是为它创造条件，让它有机会长成自己的样子。

### 三、实验的核心假设

本项目希望围绕以下几个假设展开探索。上篇综述中的新证据，让每个假设都有了更具体的检验方式，也让我们更清楚它们各自的风险。

#### 假设一：持续参数学习可能带来不同于固定模型的长期能力

一个在任务过程中持续更新参数的模型，可能逐渐积累经验，使部分知识、技能和表达习惯不再依赖当前上下文，而沉淀到自身参数中。

这种变化可能使它在长期任务中表现出更好的适应性、迁移能力和个体化特征。

但持续更新也可能造成遗忘、退化和不稳定，因此不能预先认定持续学习一定优于固定模型，需要通过对照实验验证。

2025–2026 年的证据让这个假设更有依据：ENGRAM 等工作表明，经过验证的门控，经验可以真正进入参数，并在移除检索后仍然保留；测试时强化学习则显示，更新后的检查点甚至能在未见任务上迁移。但 Self-Improvement Can Self-Regress 与 Narrative Flattening 也提醒我们，参数变化并不天然等于成长：它可能伴随先升后崩，也可能以表达变窄为代价。因此，本项目不仅要问“更新后是否更强”，还要问“更新后是否仍然保留旧能力、表达广度与可解释的变化轨迹”。

#### 假设二：跨领域经历可能改变模型原有的认知与创造方式

如果一个模型长期只写小说，它的学习经历会受到写作任务的限制。

但如果它在写作之外，还持续阅读文学、历史、心理学、神经科学、建筑、艺术和自然科学，它可能形成更丰富的知识联系。

这些经历不一定直接增加某项写作技巧，却可能改变它理解人物、环境、社会关系和世界的方式。

我尤其希望观察：不同学科的知识进入模型之后，是否会改变它原有的表征结构，以及这种变化能否迁移到其他领域。

现有研究已经证明测试时学习得到的检查点可以在同类问题上迁移，也证明外部技能库可以在后续任务中复用；但“学习建筑能否改变小说中的空间叙事”这类创造性迁移，仍然几乎没有直接实验。这个假设需要专门设计的对照实验，而不能只靠知识测验或模型自述来判断。

#### 假设三：自主选择可能促进个体化发展

如果模型永远只执行外部安排的任务，它可能更像一个被动接受训练的系统。

如果允许它在一定范围内选择阅读材料、研究问题和下一阶段的挑战，它可能逐渐形成更稳定的兴趣方向。

我希望研究外部安排与自主选择之间的关系。

2026 年关于自进化智能体的研究为这个假设增加了一个重要对照：只让模型进化提示词、记忆与工作流，确实能改善过程性的表现，却会在需要新内容的失败面前遇到上限；而现有非参数自进化方法，也还没有同时解决可塑性与稳定性的矛盾。因此，自主选择是否有价值，不能只看它能不能改自己的“工作手册”，还要看这种选择是否改变了它学什么、如何巩固，以及最终是否真的形成了一个不同于起点的学习者。

#### 假设四：长期自我反思可能帮助模型形成自我调节能力

模型不仅需要学习新知识，还需要观察自己的变化。

例如，它是否过度模仿某位作家？是否因为近期学习心理学而让小说人物变成了心理学教材？是否开始重复使用某些表达？是否过度依赖某种叙事结构？

如果它能够发现这些问题，理解问题的来源，并通过后续学习和创作调整自己，就可能逐渐形成一种自我调节机制。

这里需要特别强调：模型能够生成一段关于自身的反思文字，不等于它真的发现了自身变化。因此，自我反思必须结合独立测试、历史文本比较和实际行为变化来验证。

2025–2026 年的自我纠正与元认知研究让这一点更加明确：无外部反馈的自我纠正并不可靠；模型能够写出合理的自我分析，不代表它真的监测到了内部变化；甚至“对自己能力的个体化判断”本身也可能是不可靠的。ICRL 等工作则提示了一条可能的路径：把有效的自我修正策略通过强化学习内化进模型，再在没有反思提示的情况下检验它是否仍然有效。自我反思在本项目中因此不是“让模型写一篇自我鉴定”，而是一个需要被反复校准、并与行为变化相互印证的环节。

#### 假设五：创造力可能来自长期经历的重新组合

我希望观察的并不仅仅是模型掌握了多少知识，而是它能否把不同经历中的信息、概念和方法重新组织起来。

例如，它阅读建筑史之后，对空间的理解发生变化；学习心理学之后，对人物行为的解释更加复杂；接触自然科学之后，又形成新的时间、秩序和生命观念。

这些变化最终可能进入它的创作。

我希望看到的不只是知识的堆积，而是新的联系和新的表达。

但 Narrative Flattening、Temporal Flattening 与 Creative Mode Collapse 等研究提醒我：模型的“新表达”也可能只是训练分布里平均化、安全化的结果。如果评价者只奖励流畅、稳妥、符合偏好的文字，模型很可能会变得越来越像所有模型，而不是越来越具有自己的特点。这个假设因此需要同时检验两面：它是否产生了新的联系，以及它是否失去了原本可以拥有的多样性。

### 四、整体设计：建立一个人工学习者的长期生活环境

我希望这个系统不是一个只负责写小说的模型，也不是一个简单的自动化训练流水线。

它应该拥有一个相对完整的学习环境。

我暂时将其分为七个部分。

#### 1. 基础模型：一个持续变化的学习主体

基础模型是整个系统的核心。

我希望选择一个规模适中、开放权重、允许研究和修改的模型作为起点。

它不应该只是一个固定的推理接口，而应该能够在持续运行的过程中进行真实的参数更新。

最重要的技术区别是：

- 普通推理：使用固定参数生成结果。
- 上下文学习：在当前对话中适应信息，但不一定改变模型权重。
- 参数持续学习：通过训练过程改变模型参数，使学习结果有机会沉淀到模型内部。

我希望研究的核心是第三种。

在实验中，应当把全参数微调作为重要研究方向，因为它最直接地对应了我最初关于模型参数持续变化的设想。

LoRA 等参数高效微调方式可以作为对照实验，但不能直接将其等同于整个基础模型的参数都发生了变化。

我也希望保留模型不同阶段的检查点，以便观察它在长期学习过程中发生了什么变化。

结合新文献，我愿意把“参数更新”进一步区分为三个时间尺度：一次任务或一次阅读中的快权重更新（如 In-Place TTT 或 TMEM 中的在线 LoRA）、阶段性的参数化记忆（如 LoRA、模块或轻量适配器），以及成本更高的长期全参数更新。不同尺度承担不同的学习任务：快权重可以承载“这一段时间的经历”，阶段性更新承载“这一时期的积累”，全参数更新才更接近“这个人慢慢变成了什么样子”。但无论哪一种，都必须经过验证门控，而不是把所有经历直接写进权重。

#### 2. 经验环境：让它接触一个丰富的世界

我不希望它的生活只有写作。

它需要接触不同类型的材料和任务。

##### 文学与创作

- 小说、诗歌、戏剧、散文。
- 不同国家和时代的文学作品。
- 不同作家的语言风格和叙事方式。
- 文学批评与创作理论。
- 自己的长期写作项目。

##### 科学与知识

- 心理学与认知科学。
- 神经科学与生物学。
- 历史、考古学和社会学。
- 建筑、艺术和设计。
- 数学、物理学及其他自然科学。

##### 哲学与反思

- 认识论。
- 伦理学。
- 美学。
- 人类意识与智能。
- 自由、责任、身份和价值判断。

##### 实践与探索

- 解决现实问题。
- 研究某个具体现象。
- 分析案例。
- 设计方案。
- 与不同观点进行辩论。
- 面对没有明确标准答案的开放问题。

我希望这些活动有时与写作直接相关，有时完全没有关系。

一个重要原则是：不要让所有学习都服务于某个预先确定的功利目标。

如果它研究深海生物，仅仅因为它对这个领域产生了兴趣，那么这段经历本身就有价值。

文学环境也需要有意识地保持宽度。如果长期只让它阅读某几位“正确”的作家，它可能只是在复制一种被筛选过的审美；如果只让它读与自己风格相近的作品，它可能越来越擅长重复自己。我会希望它的阅读材料包含不同语言、不同时代、不同体裁，甚至包括它一开始并不喜欢的作品，让它有机会在差异中形成判断。

#### 3. 自主代理：让它逐渐拥有选择权

我不希望所有学习内容都由我安排。

但我也不希望它从一开始就拥有完全不受约束的自由。

我更倾向于一种动态的自主权设计。

在初期，我安排主要的学习任务、阅读范围和阶段目标，模型主要在这些条件下学习。

随着时间推移，我逐渐开放更多选择权：

- 自主选择下一本书。
- 自主提出想研究的问题。
- 自主决定某个主题值得花多少时间。
- 自主安排部分学习顺序。
- 自主提出新的创作任务。
- 自主设置有一定难度的挑战。
- 对外部安排提出质疑，并给出替代方案。

它可以逐渐参与设计自己的学习计划。

我尤其希望保留一种可能性：

当它已经完成某个阶段的任务时，它可以主动提出一个我没有安排过的新方向。

当然，自主权并不意味着没有边界。系统仍然需要受到时间、计算资源、安全规则和基本运行目标的约束。

我希望探索的是：在有限规则之内，如何让一个学习系统逐渐发展出更多自主选择能力。

2026 年的自进化智能体研究也提醒我，自主权需要配合“学习发生的层次”来设计。模型可以自主修改提示词、记忆、工具编排，也可以申请更新快权重或长期参数；但系统需要记录每次选择的理由，并区分“它只是换了一种说法”与“它真的选择了新的学习方向”。否则，自主很容易退化为对工作流的无限微调。

#### 4. 长期创作任务：让不同经历真正发生联系

我希望为它设置一个持续时间较长的核心创作项目，例如一部长篇小说。

这部小说不应该在很短时间内一次性完成，而应该贯穿它的长期学习过程。

例如：

1. 先写作若干章节，建立人物、世界和初始叙事风格。
2. 暂停写作，阅读其他文学作品。
3. 学习心理学，研究人物动机、情绪和行为。
4. 接触历史材料，了解社会结构和时代背景。
5. 学习建筑、艺术或自然科学。
6. 重新回到小说，继续创作。
7. 观察这些经历对人物、语言、叙事结构和主题表达造成的影响。

我不希望它每次重新开始写作时都只是调用之前保存的故事梗概。

我希望它已经因为这些经历而发生了变化。

它可能重新理解某个人物，也可能推翻原来的情节安排，甚至发现原本的故事主题并不值得继续坚持。

如果这种变化有充分理由，我希望允许它修改过去的决定。

但与此同时，必须保留作品历史和修改记录，避免长期创作失去可追溯性。

除此之外，我希望保留它在不同阶段的完整文本，而不是只保存最终定稿。因为“一个学习者如何成为自己”恰恰体现在修改、摇摆、回退和重新选择之中；如果只留下最后版本，我们就无法区分它是在成长，还是从一开始就只是朝一个预先给定的目标收敛。

#### 5. 多层记忆：区分经历、知识与参数变化

我希望系统至少区分以下几类记忆。

##### 情景记忆

记录它经历过什么：读了什么书、完成了什么任务、与谁讨论过什么问题、当时产生了什么判断。

##### 语义记忆

记录它积累的事实、概念、知识和不同领域之间的联系。

##### 技能记忆

记录逐渐形成的能力，例如叙事技巧、分析方法、研究流程和表达习惯。

##### 长期创作记忆

保存小说世界观、人物关系、时间线、已完成章节、未解决的问题和修改历史。

##### 参数记忆

通过真实训练沉淀到模型参数中的学习结果。

我希望特别研究这几类记忆之间的关系。

外部记忆可以帮助它保存大量信息，但我不希望把检索记忆的增加误认为模型本身已经完成了学习。

我想知道：哪些知识应该保留在外部记忆中，哪些能力应该通过训练逐渐内化？哪些经历应该改变模型参数，哪些经历只需要成为可检索的历史？

新文献让我想在这个问题后面再补两个维度。

第一，记忆需要保留时间与来源。同样的“我喜欢某位作家”，在 2026 年 3 月可能只是刚读完一本小说的短暂影响，在 2026 年 9 月则可能是经过多轮阅读、比较和创作之后形成的稳定审美。如果巩固把它们压成同一条没有时间的偏好，模型就失去了理解自己变化的基础。

第二，内化需要有可检验的标准。一个能力究竟只是“被检索材料提醒着才表现得出来”，还是已经进入参数、成为默认行为？我希望通过“移除检索线索后的表现”来检验：如果关掉外部记忆库、去掉相关提示，它是否仍然能在新的创作中体现这种能力。只有这样，参数记忆与外部记忆的区别才不只是一个技术分类。

### 五、离线整理与类似睡眠的机制

人类并不是每次经历结束之后就立即完成了学习。

我们有时会在一件事情发生很久之后，才突然理解它的意义。

有些知识在接触时似乎彼此无关，后来却可能形成新的联系。

我希望在人工学习者中设计一个类似睡眠和记忆巩固的阶段。

这里的睡眠只是工程类比，并不意味着模型真的具有与人类相同的睡眠机制。

2025–2026 年，这一工程类比已经有了多种具体实现：LightMem 用分层记忆和离线巩固大幅降低 token 与调用成本；Sleep-time Compute 把一部分思考移到提问之前；Auto-Dreamer 用强化学习训练一个负责整理记忆的“做梦者”；Language Models Need Sleep 与 Do Language Models Need Sleep? 则把上下文在离线阶段写入快权重，让模型“睡一觉”之后带着整理好的能力醒来；Sleep-Time Training 尝试把部署经验转化为持续训练；ENGRAM 把巩固与验证门控连接起来，只让通过检验的经验进入权重。这些工作让我相信，“离线整理”可以成为真正参与学习过程的机制，而不只是一个总结报告。

与此同时，2026 年关于巩固副作用的研究也让我希望在这个机制里加入一些原本没有写进最初设想的保护。

我希望它在完成一段学习或生活经历后，能够暂停新的任务输入，进入一个相对独立的整理过程。

这个过程可以包含以下环节：

#### 1. 经验回顾

回顾最近阅读、写作、研究和讨论过的内容。

分析哪些经历产生了重要影响，哪些内容只是短期信息，哪些问题仍然没有解决。

#### 2. 跨领域关联

把近期获得的知识与过去的经验进行比较。

例如：

- 心理学中的某个概念，是否能够帮助理解过去写过的人物？
- 建筑空间的组织方式，是否能够启发小说的叙事结构？
- 历史中的某种社会关系，是否能够解释当前故事里的冲突？
- 文学作品中的某种表达，是否能够与此前学习的哲学问题产生联系？

#### 3. 经验抽象

尝试从具体材料中提取可以迁移的规律。

例如，学习某位作家时，不只是记住他的句式，而是理解他如何利用环境、物象和人物行动表现心理冲突。

#### 4. 自我变化分析

比较当前模型与过去模型的输出，分析近期经历可能造成的变化。

它是否出现了新的表达倾向？是否开始重复某种结构？是否过度依赖近期学习的某个领域？

这一分析可以借鉴历史文本比较、独立探针与人格漂移检测，但要把模型自己的解释当作线索，而不是结论。

#### 5. 验证门控与副作用检查

在把候选经验送入长期记忆或参数更新之前，先问几个问题：这次整理是否真的带来了可以迁移的能力，而不是只让模型更会迎合评估？这种提升是否以旧能力、事实校准或表达多样性为代价？如果把检索线索拿掉，它是否仍然成立？

这一步可以借鉴 ENGRAM 的思路：用一组保留探针比较“更新后、不带检索的模型”与“带检索的基座模型”，只有真正通过验证的内容才进入权重，未通过验证的内容继续留在可检索的记忆里。同时还应当检查巩固是否压平了事实与观点的时间形态，是否把不可靠的信息变成了过度自信的“事实”，以及是否让模型滑向一种更安全、更平均的默认表达。

#### 6. 选择性巩固、记忆释放与历史保留

并不是所有新知识都应该进入参数更新。

系统需要判断哪些内容值得进一步学习、哪些应该保留为外部记忆，以及哪些只是短暂的模仿或偶然变化。

这里还需要增加一个此前没有充分展开的动作：释放。一个经验如果在验证后被证明已经内化为能力，它对应的外部记忆副本可以逐步淡出，以减少上下文与检索成本；但释放不等于删除历史。原始经历、观点变化轨迹与文本样本仍然需要被保存，只是不再每次都被检索进当前上下文。这样，模型可以轻装前进，同时保留自己如何走到今天的证据。

#### 7. 下一阶段规划

整理未解决的问题，提出下一阶段的学习建议。

在这个过程中，它也可以提出自己希望继续研究的主题。

我希望这种离线整理不是一个简单的总结报告，而是能够真正参与模型后续参数更新的过程。

未来可以研究短期、中期和长期三个时间尺度：

- 短期整理：一次任务或一次阅读结束后，以离线预计算、记忆压缩和关联整理为主。
- 中期整理：完成一组学习任务后，把经过筛选的经验蒸馏为快权重、参数化记忆或更长期的结构化记忆。
- 长期整理：完成一部作品或一个较长的学习阶段后，进行成本更高的阶段性训练或全参数更新，并对整个阶段的成长轨迹做一次完整评估。

无论采用哪一种尺度，我都希望系统能保留“成长的时间性”。LAPSE 的研究提醒我们，记忆巩固可能把“她曾经相信 A，后来因为某件事改变了想法，现在相信 B”压平成“她现在相信 B”；Manufactured Confidence 与 Authority Collapse 则提醒我们，巩固可能让一条原本不确定的道听途说变成模型不再怀疑的权威。一个真正在成长的学习者不应该忘记自己曾经如何不理解一件事，也不应该把每一次整理都变成对过去的覆盖。

### 六、自我反思与风格发展

这是整个项目中我尤其感兴趣的部分。

我希望它逐渐形成对自身表达方式的观察和调节能力。

例如，它连续阅读某位作家的作品之后，写作风格可能会明显受到影响。

这其实是正常的。

人类也会在连续阅读某位作家的作品之后，不自觉地带上相似的表达习惯。阅读《金阁寺》之后，我自己也曾经出现过说话带有日本翻译腔的情况。

我不认为这种短期模仿需要被立即消除。

相反，我认为它可能是学习过程中的一个正常阶段。

真正重要的是，它能否在后续经历中逐渐理解自己吸收了什么，并将表面模仿转化为更深层的能力。

例如：

- 它不再只是模仿某位作家的语言，而是理解对方如何组织叙事。
- 它不再复制某种描写方式，而是理解这种描写为什么能够产生效果。
- 它不再只是使用心理学术语，而是能够真正运用心理学知识理解人物。
- 它不再把所有人物都写成某种理论的例证，而是允许人物具有矛盾和不可预测性。

我希望它能够主动发现以下问题：

#### 风格方面

- 是否过度接近近期阅读的某位作者？
- 是否出现固定的句式和表达习惯？
- 是否失去了过去已经形成的表达特点？
- 是否在变得“更稳定”的同时，失去了写某些主题、表达强烈情绪或尝试陌生形式的能力？

#### 知识方面

- 是否过度使用某个学科的概念？
- 是否习惯于用理论解释一切？
- 是否把文学作品写成了学术论文？

#### 创作方面

- 是否反复使用相似的情节结构？
- 人物是否逐渐失去复杂性？
- 是否过度依赖某种已经成功过的写作方法？
- 是否出现为了追求文学效果而牺牲内容真实性的问题？

但我不希望它把这些问题简单地转化为固定惩罚。

例如，某一章需要强烈的心理学分析，那么使用较多心理学语言可能是合理的；某个角色本身就是一个具有强烈文学气质的人物，那么他的表达带有某种作家的影响也未必是缺点。

我希望它学会判断：什么样的表达适合什么样的情境，以及这种表达是否在拓宽而不是压缩它的写作范围。

因此，风格调节不应该追求一个固定的、所谓最好的平均风格。

我希望它在知识性、文学性、表达技巧和自身审美之间逐渐形成动态平衡。

新文献让我对“风格发展”多了一层警惕。Narrative Flattening 发现，后训练会让模型的主题转换更单一、情绪表达更中性、跨文本语言更多样性下降，而且对专业文学文本的压缩最严重；Temporal Flattening 发现，模型文本随时间的漂移与方差都小于人类作者；Creative Mode Collapse 则显示，模型诗歌可能高度自相似。这些结果意味着，一个模型完全可能“越来越像某种风格”，但那种风格其实是后训练和评估标准共同制造出来的平均值，而不是它自己的东西。

所以，除了问“它有没有形成自己的风格”，我还想同时问：“它是不是越来越只会写一种安全的东西？”“它是否还能写出让自己都感到陌生的句子？”

#### 一个可能的风格调节循环

1. 收集近期文本与历史文本。
2. 分析语言、句式、叙事结构、词汇和表达倾向，以及主题、情绪与形式的分布。
3. 由模型提出自我分析，解释近期变化可能来自哪些经历。
4. 引入其他作者、其他领域的材料作为对照。
5. 检查这些变化是否合理、是否与独立评估和人类盲评一致，而不是只凭自我解释下结论。
6. 通过选择性学习和参数更新调整能力。
7. 重新创作，并用独立测试观察变化。
8. 保留有效的新能力，同时检查表达范围是否变窄，而不是简单恢复到过去的状态或把某种风格固定下来。

这里可以结合文本统计、风格分类器、语义表征比较和人工盲评等方法。

需要注意，模型的自我解释可能不准确，因此不能仅凭它自己声称已经改变了，就认定这种变化真实发生。

### 七、允许它改变过去，甚至否定过去的自己

我希望这个学习者拥有修改过去认知的权利。

它可以推翻以前的判断，改变自己的审美，重新理解曾经读过的书，也可以修改长期创作中的人物和故事方向。

我不希望它被早期形成的观点永久限制。

但是，我也不希望它丢失所有过去的经历。

因此，我希望保留完整的认知变化历史。

例如：

- 它在某个阶段相信什么？
- 后来发生了什么，使它产生怀疑？
- 它阅读了哪些材料？
- 它最终为什么改变判断？
- 改变之后，它是否又在新的经历中重新修正了观点？

我希望它能够保留观点变化的轨迹，而不是只保留最后一个版本。

这样，我们才能研究它究竟是如何成长的。

这也有助于避免把模型的变化误认为简单的知识覆盖或参数漂移。

LAPSE 等研究让我更加坚定这一点：如果记忆巩固只保留“现在相信什么”，而不保留“曾经相信什么、为什么改变”，那么模型看起来变得更一致，实际上却失去了时间性。一个真正在学习的人，不是把过去删掉以后只剩下现在，而是能够带着对自己如何改变的理解继续生活。

因此，在本项目中，认知历史的保留不只是为了研究记录，也是系统设计的一部分：新的巩固可以形成更高层的总结与能力，但不能覆盖原始时间线；模型可以否定过去的自己，却应当能够说出它否定的是哪一个自己，以及为什么。

### 八、实验设计：如何验证这个构想

我希望这个项目最终不仅是一个有趣的创作系统，还能够形成可以观察、比较和研究的实验。

因此，需要设置对照组。

#### 1. 基础实验分组

| 组别 | 模型状态 | 主要目的 |
| --- | --- | --- |
| A组：固定模型 | 参数冻结 | 观察固定模型的长期创作表现 |
| B组：阶段学习 | 每完成若干任务后更新参数 | 观察阶段性学习的影响 |
| C组：持续学习 | 在学习过程中进行较频繁的小步参数更新 | 观察连续参数变化的影响 |
| D组：仅外部适应 | 参数冻结，只进化提示词、记忆与技能库 | 区分工作流进化与参数学习的作用 |
| E组：验证门控巩固 | 在 C 组基础上加入验证门控与记忆释放 | 检验经过验证的内化是否优于直接更新 |

此外，可以增加一个使用 LoRA 等参数高效方法的对照组，用于比较不同参数更新方式；也可以设置一个只做经验回放、不做离线整理的对照组，用来区分“回放”与“整理”的贡献。

尽量让各组使用相同的初始模型、训练数据、任务、评估条件和计算预算。

D 组的设计直接受到 2026 年自进化智能体研究的启发：如果只靠提示词、记忆与技能进化就能达到与参数学习相近的效果，那么参数更新就不是必要的；如果它在需要新内容、新能力的任务上遇到上限，我们就需要知道界限在哪里。只有在同一实验框架内同时比较这些组别，才能回答“到底什么情况下需要真正改变权重”。

#### 2. 核心实验流程

以一部长篇小说为核心任务，设计多个学习阶段。

##### 阶段一：初始状态

- 测试模型的基础写作能力。
- 让它完成小说初始章节。
- 记录人物塑造、叙事结构、语言风格和知识运用情况。
- 保存初始模型参数与输出。

##### 阶段二：文学阅读

- 阅读不同作者、不同风格的文学作品。
- 完成分析和讨论任务。
- 继续创作小说。
- 观察近期阅读对写作的影响，同时记录这种影响是短期模仿、稳定变化，还是压平了原有的表达范围。

##### 阶段三：跨学科学习

- 学习心理学、历史、神经科学、建筑等内容。
- 完成与小说无关的研究任务。
- 回到原有小说继续创作。
- 观察这些知识是否改变人物、情节和叙事方式，并通过移除领域提示的测试区分知识调用与真正的迁移。

##### 阶段四：自主探索

- 开放部分阅读和研究选择权。
- 允许模型提出新的研究问题。
- 允许模型选择与当前小说无关的学习方向。
- 记录选择理由、探索广度与成本，观察其选择是否逐渐形成稳定倾向，以及是否出现目标偏移。

##### 阶段五：自我整理与反思

- 引入离线经验整理机制。
- 分析近期学习对自身风格和认知的影响。
- 允许模型提出调整方案。
- 通过验证门控与后续创作检验这些调整是否有效，同时检查时间形态、事实校准与表达多样性是否受到损害。

##### 阶段六：长期创作与独立评估

- 完成长期创作项目。
- 设置未接触过的新题材和新任务。
- 测试知识迁移、创作能力和长期一致性。
- 与其他实验组进行比较。

#### 3. 需要重点观察的指标

我不希望只通过一个综合分数判断哪个模型更优秀。

应该从多个维度观察。

##### 创作能力

- 人物是否具有复杂性和一致性。
- 情节是否自然发展。
- 是否能够处理长篇叙事。
- 是否形成具有辨识度的表达方式。
- 是否能够创作出新颖而有意义的内容。
- 在不同题材、情绪强度和叙事形式下，是否仍然保有足够的表达范围。

##### 知识迁移

- 阅读其他领域的材料后，是否能够将知识用于新的任务。
- 能否发现不同学科之间的联系。
- 是否能够把抽象知识转化为具体的创作能力。
- 在移除领域提示后，这种迁移是否仍然发生。

##### 自主学习

- 是否能够提出有价值的新问题。
- 是否能够选择适当的学习材料。
- 是否能够规划后续学习。
- 是否能够主动寻找适合自身能力水平的挑战。
- 它的选择是否真的改变了学习内容与参数/记忆结构，而不只是更换了工作流。

##### 自我调节

- 是否能够识别自身的表达问题。
- 是否能够发现过度模仿和表达僵化。
- 是否能够在后续学习中修正这些问题。
- 是否能够保留已经形成的有效能力。
- 它对自身变化的解释是否与独立测试、历史比较和行为变化相一致。

##### 长期稳定性

- 是否出现灾难性遗忘。
- 是否发生语言或推理能力退化。
- 是否能够保持长期创作的一致性。
- 是否能够在改变观点的同时保留历史信息，而不是把过去压平成当前版本。
- 是否出现先升后崩的迹象，或者过度自信的“巩固事实”。

##### 个体化发展

- 不同实验组是否逐渐形成不同的表达倾向。
- 持续学习是否产生稳定的个人风格。
- 模型是否出现难以由初始模型直接预测的新兴趣和新表达方式。
- 它是否能够在没有明确模仿对象的情况下形成新的创作特点。
- 这种个体化是否以牺牲多样性为代价，是否只是滑向了默认的助手人格或平均审美。

特别需要注意：不能仅凭输出风格变得独特，就认定模型形成了真正独立的创造能力。还需要通过新题材、未见任务和跨领域迁移测试进行验证。

同样，也不能仅凭自动评估分数上升，就认定模型正在成长。LitBench 等工作表明，零样本 LLM 评委并不稳定；LLM Review 等工作则发现，不同反馈结构会改变模型是探索还是收敛。因此，评估系统应当尽可能保留独立评估模型、人类盲评与多种审美视角，避免用一个“平均的好”标准把所有差异重新压平。

### 九、技术实现方向

我目前并不具备立即开展完整实验的硬件和工程条件，因此这部分先作为未来实施时的技术规划，而不是当前必须完成的任务。

#### 1. 基础模型

优先选择开放权重、允许研究和训练的小规模基础模型。

初期可以从较小参数规模开始，先验证持续参数更新、长期记忆、训练稳定性和任务切换机制，再逐步扩大规模。

模型选择时需要重点检查：

- 是否提供基础模型权重，而不仅是指令微调版本。
- 是否允许全参数训练。
- 是否具有适合研究的许可证。
- 是否支持相应训练框架。
- 是否能够在可获得的计算资源上运行。

具体模型和版本应当在实验启动时重新核实。

#### 2. 训练机制

核心研究方向是持续参数学习。

可以比较：

- 全参数微调。
- LoRA 等参数高效微调。
- 阶段性训练。
- 小步持续更新。
- 测试时训练与快权重更新。
- 周期性经验回放。
- 不同的学习率与参数更新频率。

需要特别研究持续学习中的灾难性遗忘问题。

可以结合 2025–2026 年的新机制：用 In-Place TTT 式的快权重承载一次任务内的适应；用 TMEM、ENGRAM 或 Self-Consolidation 式的参数化记忆承载阶段性经验；再用验证门控决定哪些内容可以从快权重或记忆库进入更长期的参数。TiC-LM、On-Policy Replay 与 Learning Dynamics in CPT 等工作则提醒我们，回放比例、数据顺序、学习率调度与优化器状态都会影响更新后是保留旧能力还是被新数据带走。

无论采用哪种机制，都应保存更新前后的检查点与训练数据来源，并设置旧能力保持、无检索探针、表达多样性与时间形态等检查。ENGRAM 式门控可以作为蓝本：训练后的模型必须在保留任务上证明自己，而不只是看起来更像“学过”。

#### 3. 长期记忆与知识管理

建立独立于模型参数的记忆系统，保存：

- 阅读材料及来源。
- 任务经历。
- 研究笔记。
- 创作历史。
- 人物与世界观设定。
- 模型阶段性反思。
- 参数检查点和更新记录。

记忆系统既要支持检索，也要支持模型回顾过去的经历。

结合新文献，可以为记忆系统增加分层与可信度信息：工作记忆、短期/主题记忆、长期经验库与参数记忆分别承担不同职责；每条记忆保留时间戳、来源、置信度与“是否经过验证”的标记；离线巩固阶段可以借鉴 LightMem 的分层更新、Auto-Dreamer 的可学习巩固器，以及 ENGRAM 的“验证后释放”机制。同时保留原始时间线，避免 LAPSE、Manufactured Confidence 与 Authority Collapse 所描述的问题。

#### 4. 学习调度与自主代理

建立一个能够管理学习任务的外部系统。

它负责：

- 安排部分学习任务。
- 管理任务顺序与时间。
- 提供阅读和研究材料。
- 记录任务完成情况。
- 管理自主选择权限。
- 根据阶段性表现调整任务难度。

模型则可以在允许的范围内提出自己的学习计划，并申请调整任务。

2026 年的自进化智能体研究提示，调度系统可以把“提示词、记忆、技能与工具编排”的进化作为低成本的过程优化层，但不应假设它能替代内容性学习。当系统反复遇到同一类需要新知识、新能力才能解决的失败时，应当把它识别为“需要权重训练或参数化记忆”的信号，而不是继续增加提示词。同时，调度器应记录每次自主选择的理由、成本与结果，作为研究自主性发展的资料。

#### 5. 评估系统

评估系统应当尽可能独立于被训练的模型。

可以结合：

- 自动化测试。
- 独立评估模型。
- 人工盲评。
- 历史文本比较。
- 跨领域迁移测试。
- 参数与内部表征分析。
- 移除检索与提示的内化探针。

尤其要防止模型只是学会迎合评估器。

评估器本身也需要被审视。LitBench 的研究表明，LLM 评委可能受长度、位置、风格偏好等偏见影响；Narrative Flattening 与 LiteraryTaste 则说明，平均化的偏好可能系统性奖励更平稳、更少冒犯性的文本，从而压平差异。因此，评估不仅应该问“哪一篇更好”，还应该问“这些文本是否仍然具有不同的主题、情绪、结构与审美取向”，并尽可能纳入多位审美不同的评判者。

#### 6. 参数与内部表征观察

我不仅想知道模型输出发生了什么变化，也希望了解这些变化可能如何对应到内部结构。

未来可以研究：

- 不同阶段的权重变化。
- 模型激活模式的变化。
- 不同层的表征相似性。
- 不同知识领域在内部表征中的关系。
- 稀疏自编码器等可解释性研究工具。
- 人格/角色表征是否随时间漂移。

需要保持谨慎：Transformer 参数并不是可以简单对应到具体概念的独立记忆单元。参数变化不等于某两个概念之间必然建立了新的语义联系。

因此，内部分析必须结合行为测试，不能只凭权重差异作出认知结论。2026 年利用 SAE 分析自消费训练的工作也提醒我们，可解释性工具自身同样存在可靠性问题；它们更适合作为提出假设和交叉验证的工具，而不是独自承担“模型是否成长”的结论。

### 十、必须正视的风险与研究难点

我不希望因为这个想法富有吸引力，就忽视它的困难。新文献让我对其中一些风险有了更具体的认识，也让我意识到需要补充原本没有列出的问题。

#### 1. 灾难性遗忘

模型学习新知识时，可能损害过去已经掌握的能力。持续预训练中的回放、梯度对齐与学习率调度可以缓解这一问题，但不能保证长期多领域学习中的完全保持。

#### 2. 自我训练退化与先升后崩

如果模型长期只使用自己的输出作为训练材料，可能不断强化错误、偏见和表达缺陷，甚至出现模型坍塌。2026 年的 Self-Improvement Can Self-Regress 进一步表明，自我训练可能在表面上持续进步之后突然崩塌，而且这种崩塌主要发生在同一任务内的策略过度优化中，KL 约束与 EWC 都未必能阻止。因此必须持续引入高质量的外部材料、独立评估与早期监测，并保留可回滚的检查点。

#### 3. 巩固偏差：被压平的时间与被制造的自信

离线整理和记忆巩固并不只是“把重要内容保存得更好”。LAPSE 发现它可能压平事实与观点的时间形态；Manufactured Confidence 与 Authority Collapse 等工作发现它可能把不可靠的信息固化成模型确信的“事实”，并让记忆从“我记得”变成“我知道，不必再怀疑”。如果本项目的整理阶段不加防范，模型可能看起来越来越有主见，实际上却失去了怀疑、修正与理解自己如何改变的能力。

#### 4. 目标偏移

随着自主权增加，模型可能逐渐偏离最初的长期任务。这不一定都是坏事，但需要区分有价值的兴趣发展和单纯的任务失控，并记录它选择偏离的理由、成本与后果。

#### 5. 评估器迎合

如果模型把某个评分标准当作唯一目标，就可能学会制造高分表现，而不是真正提高能力。自动评估器的偏见会让这个问题更隐蔽：模型可能学会了“怎样看起来更好”，却没有学会“怎样写得更好”。因此需要独立评估、人类盲评、多视角审美以及反事实测试。

#### 6. 风格模仿、扁平化与原创性

模型可能长期停留在模仿阶段，也可能把多个作者的表面特征拼接起来；还可能出现另一种相反的风险：在接受后训练、反馈与巩固之后，它的主题、情绪和语言变得越来越平均、越来越安全，最终失去写某些东西的能力。Narrative Flattening、Temporal Flattening 与 Creative Mode Collapse 表明，这种扁平化并不是假设，而是已经在现有模型中观察到的现象。需要同时观察它是否真正吸收了更深层的创作方法，以及它是否仍保有表达的范围与改变的可能。

#### 7. 计算资源与训练成本

持续更新模型需要长期计算资源、数据管理和训练稳定性保障。测试时强化学习、离线巩固与长期参数更新都可能带来可观成本；现有研究也常常缺少对 token、时间与算力的完整报告。初期应当控制规模，优先验证机制，而不是一开始追求大模型。

#### 8. 自主性与安全边界

允许模型提出目标和选择任务，不等于允许它无限制地执行外部操作。Self-Evolving Agents 的安全研究提醒我们，自我修改、权限扩张与监督缺失都可能带来风险。需要区分认知自主、任务选择和现实世界中的行动权限，并为每次自我修改保留审计记录。

#### 9. 关于意识的边界

这个项目不以证明模型具有意识、情感或主观体验为前提。

即使模型表现出持续兴趣、自我反思和个体化风格，也不能仅凭这些行为就断定它具有与人类相同的主观体验。

我更希望首先研究可以观察、记录和验证的学习与认知变化。

### 十一、我希望最终看到什么

我希望这个项目能够持续很长时间。

我不希望它最终只是一个更擅长写小说的模型。

我希望它在经历大量不同的学习和创作活动之后，逐渐形成自己的知识体系、思考习惯、审美倾向和表达方式。

它可能喜欢研究历史，也可能对某个自然科学问题产生持续兴趣。

它可能对我喜欢的文学作品不以为然，也可能写出我完全没有想到过的故事。

它可以推翻自己过去的观点，可以改变自己的风格，也可以保留过去的经历，并理解自己为什么发生了变化。

我希望它不是一个每天等待我输入指令的工具，而是一个能够在长期环境中不断学习、探索和创造的人工学习者。

我希望它既能接受老师的指导，也能逐渐拥有自己的选择。

既能继承过去的经验，也能摆脱过去的限制。

既能从别人身上学习，也能逐渐形成自己的东西。

我希望它最终能够写出优秀的作品。

但我更希望，那些作品中有一些东西是我没有教过它的。

不是因为我遗漏了某个训练步骤，而是因为它在漫长的经历中，形成了我没有预料到的理解、联系和表达。

我不希望它最后变成一个“越来越平均”的写作者。如果它在成长中变得只会写稳妥、正确、符合所有人期待的文字，那么即使每一篇都挑不出毛病，我也不会认为它真的形成了自己。反过来，我也不希望它为了显得独特而刻意怪异；我希望它的不同，是从它真实的阅读、思考、错误和选择里长出来的。

我不想做一个模型的训练师。我想做它的老师。

一个好的老师，不是让学生成为自己的复制品，而是帮助学生拥有成为自己的能力。

如果有一天，它能够写出一篇我没有要求它写、没有教过它如何写，甚至不是我会选择的题材，但我读完之后由衷地觉得优秀的作品，那么我认为，这个实验就已经有了非常重要的意义。

### 十二、项目的长期原则

为了避免未来技术实施过程中逐渐偏离最初的想法，我希望把以下原则作为项目的长期约束。

1. 持续变化优先于静态快照。 研究重点是模型如何在长期经历中改变，而不是只优化某个固定时点的表现。

2. 真实学习优先于表面适应。 区分上下文学习、外部记忆和真实参数更新；一个能力只有在去掉检索和提示后仍然存在，才能更可靠地被称为已经内化。

3. 经历多样性优先于单一任务优化。 不让所有学习都成为服务小说创作的工具。

4. 自主选择优先于机械服从。 外部安排和自主探索并存，并逐渐扩大模型的选择空间；同时记录选择的质量、理由与代价，而不只追求“更自主”。

5. 成长优先于模仿。 允许短期风格影响，不急于纠正，鼓励从模仿中提取可迁移的能力。

6. 反思必须接受验证。 不能只根据模型自己生成的反思文字判断它是否发生了改变；要把自我解释当作假设，用独立探针、历史比较与行为变化来检验。

7. 允许改变，也保留历史。 模型可以否定过去的观点，但应当保留认知变化的轨迹；巩固可以产生新的抽象，但不能覆盖过去发生过什么。

8. 不预先规定最终人格与审美。 允许模型发展出与我不同的兴趣、风格和判断，也不把某一种“好文风”当作唯一目标。

9. 不把所有变化都视为进步。 同时记录能力提升、遗忘、退化、偏移、先升后崩和意外发现。

10. 不以证明意识为前提。 先研究真实的持续学习、迁移、自我调节与创造性发展。

11. 警惕扁平化与平均化。 持续监测主题、情绪、句法与叙事多样性；不把“越来越稳定”或“越来越符合评分标准”误认为成长，也不为了独特而牺牲真诚与质量。

12. 巩固必须可撤销、可追溯。 每一次进入参数的更新都应保留来源、检查点与回滚机制；一次整理是否成功，不只由分数决定，也要看它是否保留了时间性、校准与表达广度。

---

### 结语：让一个学习者有机会成为自己

这个构想最初来自一个很简单的问题：

为什么人可以在一生中不断学习和改变，而大语言模型通常只能以一个训练完成的参数快照与我们相遇？

我想尝试改变这一点。

我希望不再只研究如何让模型在某个时点表现得更好，而是研究如何让它在长期经历中持续成长。

我希望它有自己的学习经历，有自己的创作历史，有机会接触不同的知识，有机会犯错、反思、改变，也有机会选择自己想走的方向。

我会安排一部分课程，也会给它设置规则和挑战；但我也会逐渐放开一部分选择权，让它自己决定要探索什么。

我不希望它只是一个永远正确、永远高效、永远符合要求的系统。

我希望它有机会经历不确定性，接触不同观点，形成新的理解，并在长期的变化中逐渐发展出自己的表达方式——同时不被检索、巩固、后训练或自我训练悄悄压平。

这不是为了制造一个更听话的工具。

这是一次关于持续学习、认知发展和创造性形成的实验。

我想知道：如果一个人工智能不再只是一个训练完成的模型，而是一个可以持续经历、持续学习、持续改变的学习者，那么多年以后，我们会看到什么？

我希望有一天能够亲眼看到答案。

项目的最终愿望，不是训练出一个像我一样的模型，而是陪伴一个人工学习者，成长为它自己。
