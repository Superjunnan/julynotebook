---
title: "AI晚报 · 12.06 周日"
date: 2026-12-06 19:40:00
description: "今日主线：\n- 今日AI领域呈现开源模型与前沿技术并进的态势\n- 开源方面，Qwen4-35B-A3B模型完成去敏并发布\n- 技术前沿方面，NeurIPS 2026预览聚焦多Agent与自蒸馏"
categories: [每日资讯]
tags: [人工智能, 每日资讯, AI 晚报, 国内AI]
digest_edition: evening
digest_region: domestic
---

> 今日候选总数：40 条

> 主线：今日AI领域呈现开源模型与前沿技术并进的态势。开源方面，Qwen4-35B-A3B模型完成去敏并发布，MSRA推出极简Agent框架Freehand，CellGemma在癌症药物筛选上取得突破。技术前沿方面，NeurIPS 2026预览聚焦多Agent与自蒸馏，llm.asm项目实现纯汇编运行大模型，Swift 6移植Inkling-2-Mini模型，同时多篇论文探讨了具身智能与自动驾驶评估的新方法。

## 重点资讯

### 01 · MSRA开源的Freehand框架以极简设计在多基准测试中超越官方Harness。

微软亚洲研究院（MSRA）联合西安交通大学、浙江大学、复旦大学的研究团队推出了开源Agent Harness——Freehand。该框架摒弃了动辄数千词的系统提示词、几十个预设专用工具以及固定阈值的自动上下文压缩，仅保留约200词的运行说明、一个可自设超时的bash工具、一份模型可自行编辑的本地记忆文件，以及每轮一行实时显示开销的资源仪表盘。在横跨5大领域基准、3大前沿模型（GPT-6-astra、Claude Opus。

参考：<a class="cite" href="https://www.qbitai.com/2026/12/515599.html" target="_blank" rel="noopener noreferrer" data-cite="9. MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness｜量子位">9</a>

### 02 · llm.asm项目通过纯汇编实现RTX 3090裸机运行35B大模型。

开发者Alexey Fateev在X上展示了新项目llm.asm，该项目尝试不启动Linux、不使用NVIDIA内核模块和CUDA运行时，直接从UEFI环境启动，在RTX 3090上运行Qwen3.6-35B-A3B。这套程序使用纯x86-64汇编编写，启动程序仅528KB，后面挂着一个20.5GB的大模型。除了运行模型，它还实现了自己的网络协议栈，可以通过局域网提供OpenAI兼容API和Web Chat界面。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31956" target="_blank" rel="noopener noreferrer" data-cite="7. 删掉Linux和CUDA！纯汇编让RTX 3090「裸机」跑起35 B大模型｜AITNT 资讯">7</a>

### 03 · Google DeepMind开源的CellGemma模型能从百万种药物中筛等进展

Google DeepMind发布了名为CellGemma的生物学基础模型，该模型可以预测人类细胞在受到药物、基因编辑等干预之后会发生什么变化。谷歌已开源了这款模型，它能在消费级GPU上本地运行。在劈柴哥展示的对照实验中，甲状腺癌细胞与CAR-T免疫细胞共处48小时后毫发无损；而先用CellGemma筛选出的药物做预处理，再投入同样的CAR-T，48小时后代表癌细胞的绿色荧光几乎被彻底清空。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31948" target="_blank" rel="noopener noreferrer" data-cite="8. 抗癌重大突破！48 小时清除培养皿中的癌细胞，AI 立大功｜AITNT 资讯">8</a>

## 其他快讯

- **01 · Neur IPS 2026预览聚焦多Agent与自蒸馏等前沿方向。**：Latent Space对NeurIPS 2026进行了预览，重点阅读了关于递归智能体、自蒸馏和更快推理的内容。文章提到，去年的NeurIPS会议上与alphaXiv团队讨论了如何寻找好论文并简化尝试工作。（参考：<a class="cite" href="https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/" target="_blank" rel="noopener noreferrer" data-cite="1. Neur IPS 2026 预览：alpha Xiv 的 2026 年 Top 100 论文｜Latent Space">1</a>）
- **02 · datasette-llm 0.2a0版本发布。**：Simon Willison发布了datasette-llm 0.2a0版本，该工具用于将LLM能力集成到Datasette中。（参考：<a class="cite" href="https://simonwillison.net/2026/Dec/5/datasette-llm/" target="_blank" rel="noopener noreferrer" data-cite="3. 社区来源重点更新｜Simon Willison&#39;s W…">3</a>）
- **03 · 布鲁克林艺术空间因举办Palantir派对遭强烈反对。**：The Verge AI报道，布鲁克林Red Hook的非营利艺术场所Pioneer Works因举办Palantir的假日派对而面临强烈反对，被迫道歉。数十名艺术家包括居民DJ Haram都对此表示反对。（参考：<a class="cite" href="https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party" target="_blank" rel="noopener noreferrer" data-cite="4. 布鲁克林艺术空间举办 Palantir 派对后遭批评｜The Verge AI">4</a>）
- **04 · Assay基准测试发布，专为小语言模型设计。**：Hugging Face Posts发布了Assay基准测试，这是一个新的英语指令遵循和推理基准，专为小语言模型构建，采用Apache-2.0协议。（参考：<a class="cite" href="https://huggingface.co/posts/nerology/485633049750514" target="_blank" rel="noopener noreferrer" data-cite="5. 我们发布了 Assay：专为小语言模型构建的新英语指令遵循与推理基准｜Hugging Face 社区">5</a>）
- **05 · 25年前武汉理工的Agent论文包含当今AI热词。**：AITNT资讯报道，网友挖掘出中国研究人员25年前的论文《基于多Agent技术的CAPP系统体系结构的研究》，该论文发表于2001年的《中国机械工程》。论文讨论了自主行动、任务拆解、学习与记忆、多Agent协作等方向，甚至涉及Agent的记忆能力设计。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31945" target="_blank" rel="noopener noreferrer" data-cite="2. 上世纪国产Agent论文火了！满篇当今AI热词，武汉理工出品｜AITNT 资讯">2</a>）
- **06 · Swift 6运行时成功移植Inkling-2-Mini模型。**：Hugging Face Posts报道，开发者花费两周时间在48GB M3 Max上构建了两个零Python的Swift 6运行时，用于运行26.4B MoE VLM模型Inkling-2-Mini。（参考：<a class="cite" href="https://huggingface.co/posts/alexpospekhov/151659283609621" target="_blank" rel="noopener noreferrer" data-cite="6. 在 48 GB M3 Max 上构建两个零 Python Swift 6 运行时｜Hugging Face 社区">6</a>）

## 核心论文

- **通过扩展实现可靠物理智能**：该论文提出ABot-World-0.5，通过结合Iris-5B和Halo-30B模型，探索物理智能如何随交互数据和模型容量扩展，强调因果链的完整性。 <a class="cite" href="https://huggingface.co/papers/2612.05986" target="_blank" rel="noopener noreferrer" data-cite="10. ABot-World-0.5：通过扩展实现可靠物理智能｜Hugging Face 论文">10</a>
- **完整且可分解环境的智能体重建**：论文提出ARC3D，利用LLM智能体从多视图视频和LiDAR重建完整的、可分解的3D环境，解决了户外驾驶场景重建的难题。 <a class="cite" href="https://huggingface.co/papers/2612.02599" target="_blank" rel="noopener noreferrer" data-cite="11. ARC3 D：完整且可分解3 D环境的智能体重建｜Hugging Face 论文">11</a>
- **将确定性连续程序编译进预训练权重**：该论文介绍Dominant-Beacon Orthogonal Preemption方法，将确定性连续程序嵌入到稀疏MoE模型的冷专家中，实现零梯度编译。 <a class="cite" href="https://huggingface.co/papers/2612.04520" target="_blank" rel="noopener noreferrer" data-cite="12. 将确定性连续程序编译进预训练Transformer权重｜Hugging Face 论文">12</a>
- **不要在你训练的地方测试**：论文指出NAVSIMv1基准测试中89.6%的测试场景与训练场景地理重叠，这会夸大端到端驾驶模型的得分，并提出地理分离的评估方法。 <a class="cite" href="https://huggingface.co/papers/2611.28177" target="_blank" rel="noopener noreferrer" data-cite="13. 不要在你训练的地方测试：地理重叠夸大了端到端驾驶得分｜Hugging Face 论文">13</a>
- **具身智能体持续经验进化的自改进**：论文提出EmbodiEvo框架，利用执行反馈和组合经验图联合演化经验和关系，提升具身智能体在未见任务上的成功率。 <a class="cite" href="https://huggingface.co/papers/2612.03276" target="_blank" rel="noopener noreferrer" data-cite="14. Embodi Evo：具身智能体持续经验进化的自改进｜Hugging Face 论文">14</a>
- **迷路在校园：评估野外视觉语言**：论文提出了一个新的基准，用于评估视觉语言模型在真实世界户外3D环境中的具身空间推理能力，揭示了当前模型在精细空间预判和自我定位上的困难。 <a class="cite" href="https://huggingface.co/papers/2611.33145" target="_blank" rel="noopener noreferrer" data-cite="15. 迷路在校园：评估野外视觉语言模型的具身空间推理｜Hugging Face 论文">15</a>

## 参考来源

- <span id="ref-1">1.</span> <a href="https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/" target="_blank" rel="noopener noreferrer">Neur IPS 2026 预览：alpha Xiv 的 2026 年 Top 100 论文｜Latent Space</a>
- <span id="ref-2">2.</span> <a href="https://aitntnews.com/newDetail.html?newId=31945" target="_blank" rel="noopener noreferrer">上世纪国产Agent论文火了！满篇当今AI热词，武汉理工出品｜AITNT 资讯</a>
- <span id="ref-3">3.</span> <a href="https://simonwillison.net/2026/Dec/5/datasette-llm/" target="_blank" rel="noopener noreferrer">社区来源重点更新｜Simon Willison&#39;s W…</a>
- <span id="ref-4">4.</span> <a href="https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party" target="_blank" rel="noopener noreferrer">布鲁克林艺术空间举办 Palantir 派对后遭批评｜The Verge AI</a>
- <span id="ref-5">5.</span> <a href="https://huggingface.co/posts/nerology/485633049750514" target="_blank" rel="noopener noreferrer">我们发布了 Assay：专为小语言模型构建的新英语指令遵循与推理基准｜Hugging Face 社区</a>
- <span id="ref-6">6.</span> <a href="https://huggingface.co/posts/alexpospekhov/151659283609621" target="_blank" rel="noopener noreferrer">在 48 GB M3 Max 上构建两个零 Python Swift 6 运行时｜Hugging Face 社区</a>
- <span id="ref-7">7.</span> <a href="https://aitntnews.com/newDetail.html?newId=31956" target="_blank" rel="noopener noreferrer">删掉Linux和CUDA！纯汇编让RTX 3090「裸机」跑起35 B大模型｜AITNT 资讯</a>
- <span id="ref-8">8.</span> <a href="https://aitntnews.com/newDetail.html?newId=31948" target="_blank" rel="noopener noreferrer">抗癌重大突破！48 小时清除培养皿中的癌细胞，AI 立大功｜AITNT 资讯</a>
- <span id="ref-9">9.</span> <a href="https://www.qbitai.com/2026/12/515599.html" target="_blank" rel="noopener noreferrer">MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness｜量子位</a>
- <span id="ref-10">10.</span> <a href="https://huggingface.co/papers/2612.05986" target="_blank" rel="noopener noreferrer">ABot-World-0.5：通过扩展实现可靠物理智能｜Hugging Face 论文</a>
- <span id="ref-11">11.</span> <a href="https://huggingface.co/papers/2612.02599" target="_blank" rel="noopener noreferrer">ARC3 D：完整且可分解3 D环境的智能体重建｜Hugging Face 论文</a>
- <span id="ref-12">12.</span> <a href="https://huggingface.co/papers/2612.04520" target="_blank" rel="noopener noreferrer">将确定性连续程序编译进预训练Transformer权重｜Hugging Face 论文</a>
- <span id="ref-13">13.</span> <a href="https://huggingface.co/papers/2611.28177" target="_blank" rel="noopener noreferrer">不要在你训练的地方测试：地理重叠夸大了端到端驾驶得分｜Hugging Face 论文</a>
- <span id="ref-14">14.</span> <a href="https://huggingface.co/papers/2612.03276" target="_blank" rel="noopener noreferrer">Embodi Evo：具身智能体持续经验进化的自改进｜Hugging Face 论文</a>
- <span id="ref-15">15.</span> <a href="https://huggingface.co/papers/2611.33145" target="_blank" rel="noopener noreferrer">迷路在校园：评估野外视觉语言模型的具身空间推理｜Hugging Face 论文</a>
