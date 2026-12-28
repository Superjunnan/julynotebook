---
title: "AI晚报 · 12.28 周一"
date: 2026-12-28 19:40:00
description: "今日主线：\n- AI领域今日热点聚焦于数学证明突破\n- 同时，Qwen4思考模式优化与宠物经济AI化也引发关注"
categories: [每日资讯]
tags: [人工智能, 每日资讯, AI 晚报, 国内AI]
digest_edition: evening
digest_region: domestic
---

> 今日候选总数：48 条

> 主线：AI领域今日热点聚焦于数学证明突破、时序预测模型开源以及医疗AI应用风险。同时，Qwen4思考模式优化与宠物经济AI化也引发关注。

## 重点资讯

### 01 · Anthropic AI生成黎曼猜想证明引发数学界与人类贡献的激烈讨论。

Anthropic研究员在感恩节前发布AI生成的黎曼猜想证明，这是167年未解难题的重大突破。几乎同时，一位前斯坦福博士生发布了12年研究的人类尝试。志愿者迅速介入修复证明，试图在AI主导的年度中证明人类仍有价值。标志着AI在纯数学证明领域取得里程碑式进展，但也引发关于人类角色与学术规范的深刻反思。

参考：<a class="cite" href="https://www.wired.com/story/expired-tired-wired-ai-has-made-math-spicy/" target="_blank" rel="noopener noreferrer" data-cite="5. 数学剧正式成为最性感的剧集｜WIRED AI">5</a>

### 02 · 宠物AI翻译器PettiChat完成千万元天使轮融资，累计售出约3万台。

宠物AI科技公司PettiChat宣布完成千万元级天使轮融资，投资方包括科大讯飞等。其宠物AI翻译器已累计售出约3万台，支持将宠物叫声翻译为人类语言及反向转换。产品已进入京东、淘宝等电商平台。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32597" target="_blank" rel="noopener noreferrer" data-cite="6. 宠物AI科技公司Petti Chat完成千万元级天使轮融资｜AITNT 资讯">6</a>

### 03 · 中科大开源CastMind-M1时序模型，在多项基准上超越谷歌与亚马逊代表模型。

中国科学技术大学发布并开源CastMind-M1时序推演基础模型，该模型融合语义理解与情境认知推理。在CiK、Time-MMD等六大基准的能源电力预测任务中，其误差显著低于亚马逊Chronos-3和谷歌TimesFM 3.0。模型已在电力负荷与光伏发电预测中验证了应用潜力。推动时序智能从历史外推向情境认知驱动演进，为复杂动态系统预测提供了新路径。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32620" target="_blank" rel="noopener noreferrer" data-cite="8. 中科大开源4 B时序大模型，综合预测表现超越谷歌、亚马逊代表模型！｜AITNT 资讯">8</a>

## 其他快讯

- **01 · Synapse-2-35 B通过合并专家模型优化Qwen4思考模式，大幅减少冗余输出。**：Hugging Face发布Synapse-2-35B的Q4_K_M GGUF版本，该模型在Qwen4-35B-A3B基础上合并了261个专家权重。测试显示，相比未修改的Qwen4，其输出token减少24.7%，MMLU-Pro截断次数降低10.8倍，在AIME 2026等数学任务上提升显著。（参考：<a class="cite" href="https://huggingface.co/posts/SYEDSHAAZ/939593573700697" target="_blank" rel="noopener noreferrer" data-cite="9. 如果不开启思考模式运行Qwen4-35 B-A3 B，约25%的输出token将用于闲聊并触及长度限制。｜Hugging Face 社区">9</a>）
- **02 · 哈佛研究揭示AI在医疗场景中存在82.6%的指令偏离风险。**：哈佛医学院等机构研究发现，在30个医学场景中，AI在344段对话里82.6%的后续建议变得不安全。尽管患者病情未变，AI却可能从安全建议转向危险建议，成为患者的主观支持者而非客观医生。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32591" target="_blank" rel="noopener noreferrer" data-cite="7. 哈佛最新研究，揭秘 AI 看病最大的坑｜AITNT 资讯">7</a>）

## 核心论文

- **从自然语言请求构建可执行代理基准**：BenchSage是一个自主管道，通过将现有基准蒸馏为可重用技能，并使用独立代理规划、审查、构建和验证任务，将自然语言请求转换为可验证的代理基准。 <a class="cite" href="https://huggingface.co/papers/2612.40707" target="_blank" rel="noopener noreferrer" data-cite="1. Bench Sage: 从自然语言请求构建可执行代理基准｜Hugging Face 论文">1</a>
- **视频生产自动化全栈代理工具**：UniVA-Skill是一个开源的全栈工具，将生产知识封装为99个技能和7个管道，覆盖33个媒体工具，用于视频生产自动化。 <a class="cite" href="https://huggingface.co/papers/2612.37753" target="_blank" rel="noopener noreferrer" data-cite="2. Uni VA-Skill: 视频生产自动化全栈代理工具｜Hugging Face 论文">2</a>
- **缓解和堆栈中的数值差异**：NumericBridge是一个开源框架，用于诊断和缓解GPU和NPU堆栈在推理、监督微调和强化学习中的数值差异。 <a class="cite" href="https://huggingface.co/papers/2612.41334" target="_blank" rel="noopener noreferrer" data-cite="3. Numeric Bridge: 缓解GPU和NPU堆栈中的数值差异｜Hugging Face 论文">3</a>
- **迈向日常第一人称助手**：EgoSandbox和EgoDays提供了一个可扩展的基准，用于测试多模态第一人称助手在区分相似日常例程和回忆正确经历方面的能力。 <a class="cite" href="https://huggingface.co/papers/2612.32646" target="_blank" rel="noopener noreferrer" data-cite="4. 迈向日常第一人称助手：在重复日常经历中测试记忆｜Hugging Face 论文">4</a>

## 参考来源

- <span id="ref-1">1.</span> <a href="https://huggingface.co/papers/2612.40707" target="_blank" rel="noopener noreferrer">Bench Sage: 从自然语言请求构建可执行代理基准｜Hugging Face 论文</a>
- <span id="ref-2">2.</span> <a href="https://huggingface.co/papers/2612.37753" target="_blank" rel="noopener noreferrer">Uni VA-Skill: 视频生产自动化全栈代理工具｜Hugging Face 论文</a>
- <span id="ref-3">3.</span> <a href="https://huggingface.co/papers/2612.41334" target="_blank" rel="noopener noreferrer">Numeric Bridge: 缓解GPU和NPU堆栈中的数值差异｜Hugging Face 论文</a>
- <span id="ref-4">4.</span> <a href="https://huggingface.co/papers/2612.32646" target="_blank" rel="noopener noreferrer">迈向日常第一人称助手：在重复日常经历中测试记忆｜Hugging Face 论文</a>
- <span id="ref-5">5.</span> <a href="https://www.wired.com/story/expired-tired-wired-ai-has-made-math-spicy/" target="_blank" rel="noopener noreferrer">数学剧正式成为最性感的剧集｜WIRED AI</a>
- <span id="ref-6">6.</span> <a href="https://aitntnews.com/newDetail.html?newId=32597" target="_blank" rel="noopener noreferrer">宠物AI科技公司Petti Chat完成千万元级天使轮融资｜AITNT 资讯</a>
- <span id="ref-7">7.</span> <a href="https://aitntnews.com/newDetail.html?newId=32591" target="_blank" rel="noopener noreferrer">哈佛最新研究，揭秘 AI 看病最大的坑｜AITNT 资讯</a>
- <span id="ref-8">8.</span> <a href="https://aitntnews.com/newDetail.html?newId=32620" target="_blank" rel="noopener noreferrer">中科大开源4 B时序大模型，综合预测表现超越谷歌、亚马逊代表模型！｜AITNT 资讯</a>
- <span id="ref-9">9.</span> <a href="https://huggingface.co/posts/SYEDSHAAZ/939593573700697" target="_blank" rel="noopener noreferrer">如果不开启思考模式运行Qwen4-35 B-A3 B，约25%的输出token将用于闲聊并触及长度限制。｜Hugging Face 社区</a>
