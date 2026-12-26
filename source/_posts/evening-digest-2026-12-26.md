---
title: "AI晚报 · 12.26 周六"
date: 2026-12-26 19:40:00
description: "今日主线：\n- AI领域今日热点聚焦于多模态与生成式技术的突破\n- 同时，多篇关于多智能体系统、强化学习优化及组织AGI的学术论文也等进展"
categories: [每日资讯]
tags: [人工智能, 每日资讯, AI 晚报, 国内AI]
digest_edition: evening
digest_region: domestic
---

> 今日候选总数：67 条

> 主线：AI领域今日热点聚焦于多模态与生成式技术的突破，包括阿里HappyShrimp 2.0音乐模型、MAGI-2视频模型发布以及企业级Token治理实践。同时，多篇关于多智能体系统、强化学习优化及组织AGI的学术论文也引发了广泛关注。

## 重点资讯

### 01 · 阿里HappyShrimp 2.0显著提升AI音乐创作精细度与可控性。

阿里推出新一代AI音乐生成模型HappyShrimp 2.0，支持三段音频混合参考、音色克隆、局部修改歌词旋律及10分钟长音频生成。该模型首次开放API调用，并与AI视频模型联动，标志着AI音乐创作正朝着更精细、更可控的方向发展。标志着AI音乐生成工具在创作自由度与精细控制能力上的重要升级。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32542" target="_blank" rel="noopener noreferrer" data-cite="4. AI音乐开始「精装修」了！阿里Happy Shrimp 2.0实测｜AITNT 资讯">4</a>

### 02 · MAGI-2以低成本与高精度成为全球首个480B MoE音视频同构视频模型。

中国创业公司Sand AI发布的MAGI-2模型，是全球首个在480B MoE规模上跑通原生音视频同构、30秒长镜头及20路多模态参考的模型，登顶Artificial Analysis榜单世界第一，并将推理成本降至对手近1/10。在巨头环伺下，以技术创新与成本优势实现了视频生成领域的突破。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32530" target="_blank" rel="noopener noreferrer" data-cite="5. 巨头环伺之下，如何做出世界第一的视频模型？｜对谈 Sand AI，复盘 MAGI-2 的几个关键决策｜AITNT 资讯">5</a>

### 03 · Google Gemini将Gems功能升级为Skills，并免费向所有用户提供。

Google Gemini AI应用将原有的Gems定制功能升级为Skills，用户无需订阅即可使用。这一调整旨在为不同场景提供更灵活的AI助手，并扩大了服务的覆盖范围。降低了用户使用定制化AI功能的门槛，提升了生态开放性。

参考：<a class="cite" href="https://www.wired.com/story/google-gemini-ai-gems-are-becoming-skills-and-theyre-free-for-everyone-to-use/" target="_blank" rel="noopener noreferrer" data-cite="3. Google Gemini AI Gems 正在变成技能——且人人免费使用｜WIRED AI">3</a>

## 其他快讯

- **01 · 企业AI应用面临Token消耗二八失衡挑战，需加强治理。**：Meta与Salesforce等企业开始通过岗位配额与开支上限管理AI Token消耗。数据显示，仅20%的AI任务消耗了企业80%以上的Token预算，反映出企业应用AI时在鼓励使用与控制成本之间的矛盾。Token治理已成为企业规模化应用AI的关键瓶颈。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=32536" target="_blank" rel="noopener noreferrer" data-cite="6. 20%任务吃掉80%Token预算！大模型算账指南来了｜AITNT 资讯">6</a>）
- **02 · 百度Unlimited-SVG模型可在手机端将平面图标转换为可编辑SVG。**：百度推出的Unlimited-SVG模型可在Galaxy S26手机CPU上运行，将平面图标转换为带有命名部件的SVG，支持重新着色和移动，为移动端矢量编辑提供了新工具。（参考：<a class="cite" href="https://huggingface.co/posts/mlboydaisuke/532394062624634" target="_blank" rel="noopener noreferrer" data-cite="11. 百度在 Galaxy S26 上实现无限 SVG：将扁平图标转换为可重命名、可移动的 SVG｜Hugging Face 社区">11</a>）
- **03 · Anthropic指出Claude 5.6过于严格的安全规则限制了内部生产力。**：Anthropic工程师Sholto Douglas表示，Claude 5.6虽然是最智能的模型之一，但过于关注规则和护栏，导致内部生产力受限，需要定期清理其自设规则。（参考：<a class="cite" href="https://simonwillison.net/2026/Dec/26/sholto-douglas/" target="_blank" rel="noopener noreferrer" data-cite="2. 引用 Anthropic 的 Sholto Douglas｜Simon Willison&#39;s W…">2</a>）
- **04 · Memora X W1通过强化学习训练记忆写入步骤，显著降低序列化记忆开销。**：MemoraX W1研究提出了一种基于Qwen3.5-9B的记忆写入模型，通过两阶段强化学习训练，将序列化记忆标记减少了52.1%，同时提升了问答质量。（参考：<a class="cite" href="https://huggingface.co/posts/savoji/381203867426997" target="_blank" rel="noopener noreferrer" data-cite="1. 9 B 内存写入器将序列化代理记忆减少 52.1%，QA 点数减少 3.13｜Hugging Face 社区">1</a>）

## 核心论文

- **超越单一智能体**：论文提出一种多智能体信息流控制防御机制，通过将不可信内容设为不透明引用并限制通信模式，防止提示注入在多智能体系统中的传播。 <a class="cite" href="https://huggingface.co/papers/2612.37946" target="_blank" rel="noopener noreferrer" data-cite="10. 超越单一智能体：多智能体LLM系统中的信息流控制防御｜Hugging Face 论文">10</a>
- **Nesterov策略优化**：论文提出一种基于Nesterov更新锚定策略的离策略强化学习算法，通过稳定训练过程提升任务准确性，同时保持大语言模型的通用文本困惑度。 <a class="cite" href="https://huggingface.co/papers/2612.41057" target="_blank" rel="noopener noreferrer" data-cite="8. Nesterov策略优化｜Hugging Face 论文">8</a>
- **组织：从自主智能体到自进化组织**：论文将通用智能重构为持久、自进化的基础模型智能体组织，强调角色适应、共享记忆和安全规则在复杂任务中的重要性。 <a class="cite" href="https://huggingface.co/papers/2612.31967" target="_blank" rel="noopener noreferrer" data-cite="9. 组织AGI：从自主智能体到自进化组织｜Hugging Face 论文">9</a>
- **通过专业工作流评估多模态智能体**：论文提出基于专业CAD工作流的130项生产力任务基准，评估多模态大语言模型在长时程工作流中的表现，发现现有模型难以满足专业制造要求。 <a class="cite" href="https://huggingface.co/papers/2612.41332" target="_blank" rel="noopener noreferrer" data-cite="7. CADFlow：通过专业CAD工作流评估多模态智能体｜Hugging Face 论文">7</a>
- **语言如何重塑智能体交接中的工作**：论文探讨自然语言属性如何影响LLM智能体在交接过程中的工作流，分析语言在传递理解、成功标准及剩余任务中的作用。 <a class="cite" href="https://huggingface.co/papers/2612.40097" target="_blank" rel="noopener noreferrer" data-cite="12. State in Plain Words：语言如何重塑LLM智能体交接中的工作｜Hugging Face 论文">12</a>
- **什么驱动了在线自蒸馏？从特权**：论文系统研究特权上下文（如参考解或环境反馈）对自蒸馏训练的影响，发现其并不总能提升推理能力，甚至可能降低性能。 <a class="cite" href="https://huggingface.co/papers/2612.40749" target="_blank" rel="noopener noreferrer" data-cite="13. 什么驱动了在线自蒸馏？从特权信息到认识论对比｜Hugging Face 论文">13</a>

## 参考来源

- <span id="ref-1">1.</span> <a href="https://huggingface.co/posts/savoji/381203867426997" target="_blank" rel="noopener noreferrer">9 B 内存写入器将序列化代理记忆减少 52.1%，QA 点数减少 3.13｜Hugging Face 社区</a>
- <span id="ref-2">2.</span> <a href="https://simonwillison.net/2026/Dec/26/sholto-douglas/" target="_blank" rel="noopener noreferrer">引用 Anthropic 的 Sholto Douglas｜Simon Willison&#39;s W…</a>
- <span id="ref-3">3.</span> <a href="https://www.wired.com/story/google-gemini-ai-gems-are-becoming-skills-and-theyre-free-for-everyone-to-use/" target="_blank" rel="noopener noreferrer">Google Gemini AI Gems 正在变成技能——且人人免费使用｜WIRED AI</a>
- <span id="ref-4">4.</span> <a href="https://aitntnews.com/newDetail.html?newId=32542" target="_blank" rel="noopener noreferrer">AI音乐开始「精装修」了！阿里Happy Shrimp 2.0实测｜AITNT 资讯</a>
- <span id="ref-5">5.</span> <a href="https://aitntnews.com/newDetail.html?newId=32530" target="_blank" rel="noopener noreferrer">巨头环伺之下，如何做出世界第一的视频模型？｜对谈 Sand AI，复盘 MAGI-2 的几个关键决策｜AITNT 资讯</a>
- <span id="ref-6">6.</span> <a href="https://aitntnews.com/newDetail.html?newId=32536" target="_blank" rel="noopener noreferrer">20%任务吃掉80%Token预算！大模型算账指南来了｜AITNT 资讯</a>
- <span id="ref-7">7.</span> <a href="https://huggingface.co/papers/2612.41332" target="_blank" rel="noopener noreferrer">CADFlow：通过专业CAD工作流评估多模态智能体｜Hugging Face 论文</a>
- <span id="ref-8">8.</span> <a href="https://huggingface.co/papers/2612.41057" target="_blank" rel="noopener noreferrer">Nesterov策略优化｜Hugging Face 论文</a>
- <span id="ref-9">9.</span> <a href="https://huggingface.co/papers/2612.31967" target="_blank" rel="noopener noreferrer">组织AGI：从自主智能体到自进化组织｜Hugging Face 论文</a>
- <span id="ref-10">10.</span> <a href="https://huggingface.co/papers/2612.37946" target="_blank" rel="noopener noreferrer">超越单一智能体：多智能体LLM系统中的信息流控制防御｜Hugging Face 论文</a>
- <span id="ref-11">11.</span> <a href="https://huggingface.co/posts/mlboydaisuke/532394062624634" target="_blank" rel="noopener noreferrer">百度在 Galaxy S26 上实现无限 SVG：将扁平图标转换为可重命名、可移动的 SVG｜Hugging Face 社区</a>
- <span id="ref-12">12.</span> <a href="https://huggingface.co/papers/2612.40097" target="_blank" rel="noopener noreferrer">State in Plain Words：语言如何重塑LLM智能体交接中的工作｜Hugging Face 论文</a>
- <span id="ref-13">13.</span> <a href="https://huggingface.co/papers/2612.40749" target="_blank" rel="noopener noreferrer">什么驱动了在线自蒸馏？从特权信息到认识论对比｜Hugging Face 论文</a>
