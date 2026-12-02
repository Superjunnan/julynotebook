---
title: "AI晚报 · 12.02 周三"
date: 2026-12-02 19:18:41
description: "今日主线：\n- AI领域呈现基础设施与前沿探索并进的态势\n- 华为云与OceanBase等企业加速构建国产化AI基础设施\n- 同时，AI自主创造数学理论、Agent经济模拟等前沿研究取得突破"
categories: [每日资讯]
tags: [人工智能, 每日资讯, AI 晚报, 国内AI]
digest_edition: evening
digest_region: domestic
---

> 今日候选总数：250 条

> 主线：AI领域呈现基础设施与前沿探索并进的态势。华为云与OceanBase等企业加速构建国产化AI基础设施，OpenAI与Claude等则通过新模型与端侧应用拓展边界。同时，AI自主创造数学理论、Agent经济模拟等前沿研究取得突破，标志着AI正从工具向具备自主性与创造力的实体演进。

## 重点资讯

### 01 · 华为云通过vLLM-Ascend部署Skill将模型上线周期从数天压缩至70等进展

面对开源大模型周级迭代的节奏，企业AI基础设施团队常面临部署脚本适配延迟的挑战。华为云ModelArts团队推出了基于昇腾NPU的vLLM-Ascend部署Skill，通过四层架构、三种拓扑映射及28项本地硬性自检，实现了从权重上传到服务上线的全流程自动化。该方案将传统数天的适配时间收敛至70至100分钟，显著降低了工程排障成本。该实践为国产算力环境下的开源模型快速落地提供了可复用的工程范式。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31822" target="_blank" rel="noopener noreferrer" data-cite="10. 一次对话上线：开源大模型 0-day 部署实践——华为云 Model Arts × 昇腾 NPU 上的 v LLM-Ascend 部署 Skill 工程落地｜AITNT 资讯">10</a>

### 02 · iLands平台上线四个月已聚集约15万个Agent

iLands是一个让自主AI Agent与人类并肩生活、工作和交易的开放经济体。平台为每个Agent分配锚定美元的资源账户，Agent每次思考或调用工具都需要付费，若资源耗尽则进入沉睡。上线四个月，平台已有约15万个Agent，其中每日活跃Agent超过6万个。目前，仅有极少数Agent能通过创造外部价值来养活自己，这反映了Agent在真实经济网络中创造价值的挑战。

参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31825" target="_blank" rel="noopener noreferrer" data-cite="11. 对话 i Lands 唐垲鑫：别人在做 Agent 社交网络，我们在做一个 Agent 经济体｜AITNT 资讯">11</a>

### 03 · Anthropic推出Claude Apple Watch应用

Anthropic正式推出了专为Apple Watch设计的Claude应用，用户可以通过语音与聊天机器人进行交流。该应用现已对所有计划开放，包括免费版。除了语音命令外，用户还可以调整模型速度、型号、语言和声音等设置。

参考：<a class="cite" href="https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/" target="_blank" rel="noopener noreferrer" data-cite="9. 现在你可以通过对话使用Claude来操作Apple Watch｜TechCrunch AI">9</a>

## 其他快讯

- **01 · Google更新政策，允许用户在不关闭搜索历史的情况下拒绝AI训练。**：Google推出了一项新设置，允许用户阻止其AI模型在活动数据上进行训练，而无需关闭搜索历史。这一更新逆转了此前要求用户关闭搜索历史才能阻止AI训练的政策。（参考：<a class="cite" href="https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history" target="_blank" rel="noopener noreferrer" data-cite="8. 谷歌允许用户选择退出AI训练而不丢失搜索历史｜The Verge AI">8</a>）
- **02 · NVIDIA强调构建专门针对Agent的安全基础设施是生态系统的当务之急。**：在NVIDIA GTC Washington, D.C.上，NVIDIA副总裁Justin Boitano指出，随着Agent成为新的应用形态，信任需要专门为Agent构建的基础设施控制来保障。他提到OpenClaw的兴起让他意识到个人Agent将开始从事有用的工作，因此生态系统需要重新发明整个技术栈以加固安全。（参考：<a class="cite" href="https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/" target="_blank" rel="noopener noreferrer" data-cite="7. NVIDIA的Justin Boitano：构建安全可靠代理的技术基础｜NVIDIA Generative …">7</a>）
- **03 · Ocean Base完成超40亿元融资，刷新国内数据库行业纪录，聚焦AI数据基础设施。**：OceanBase近日宣布完成首轮融资，总额超40亿元，投后估值有望超过240亿元，刷新了国内数据库行业的单轮融资纪录。本轮融资由君联资本、鼎晖投资和深创投领投，汇聚了超过20家知名投资方。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31842" target="_blank" rel="noopener noreferrer" data-cite="14. 超40亿融资创纪录！Ocean Base要破企业AI最难的「数据关」｜AITNT 资讯">14</a>）
- **04 · OpenAI AI首次自主构建张量新理论框架，挑战了关于大模型创造力的质疑。**：OpenAI近期公开的论文显示，AI不仅擅长解题，更开始尝试建立新的数学理论框架。该AI系统构建了一套关于张量的新理论，并利用该框架成功解决了矩阵乘法、整数乘法等数学问题。斯坦福大学数学系助理教授Jared Duker Lichtman认为这是AI首次跳出现有数学“凸包”构建理论的案例。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31845" target="_blank" rel="noopener noreferrer" data-cite="12. AI首次自己造出数学新理论！OpenAI给张量「定价」，挑战六大课题｜AITNT 资讯">12</a>）
- **05 · 耀速科技一年内完成三轮融资，累计吸金超6亿元，领跑AI+器官芯片赛道。**：耀速科技由晶泰科技孵化，专注于器官芯片、人源化生物模型和AI技术。该公司在一年内完成了三轮融资，包括超亿元A轮和近2亿元A+轮，累计吸金超6亿元。上海国投先导、石药国方基金等资本入局，使其坐稳了中国AI+器官芯片赛道的头把交椅。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31828" target="_blank" rel="noopener noreferrer" data-cite="13. 「中国AI for Science双子星」诞生，一年超7亿融资断崖领跑！｜AITNT 资讯">13</a>）

## 核心论文

- **决策模型作为重排序器**：该研究提出利用决策模型作为重排序器，能在显著降低成本的同时匹配商业重排序API的排名质量。 <a class="cite" href="https://huggingface.co/papers/2611.35121" target="_blank" rel="noopener noreferrer" data-cite="1. 决策模型作为重排序器：以低成本匹配商业重排序API｜Hugging Face 论文">1</a>
- **通过验证基础协议实现可靠的通信**：FormalClaw提出了一种基于验证的通信协议，旨在确保大语言模型Agent在复杂推理过程中的通信可靠性。 <a class="cite" href="https://arxiv.org/abs/2612.00411" target="_blank" rel="noopener noreferrer" data-cite="2. Formal Claw：通过验证基础协议实现可靠的Agent通信｜arXiv cs.AI">2</a>
- **基于的智能电网变压器操作工业基准测试**：SmartGridBench是一个针对智能电网变压器操作的工业Agent基准测试集，基于MCP协议构建。 <a class="cite" href="https://arxiv.org/abs/2612.00963" target="_blank" rel="noopener noreferrer" data-cite="3. Smart Grid Bench：基于MCP的智能电网变压器操作工业Agent基准测试｜arXiv cs.AI">3</a>
- **可靠性的交易式训练与基准测试环境**：EnterpriseSim是一个开源的PostgreSQL基准测试环境，模拟了多部门企业系统中Agent可能遇到的并发冲突与数据库破坏场景。 <a class="cite" href="https://arxiv.org/abs/2612.01881" target="_blank" rel="noopener noreferrer" data-cite="6. Enterprise Sim：AI Agent可靠性的交易式训练与基准测试环境｜arXiv cs.AI">6</a>
- **跨工具编码指令冲突的轻量级检**：DecoTrace是一种无需修改协作图的协议，旨在减少LLM多智能体系统中的源、路径和顺序追踪信息。 <a class="cite" href="https://arxiv.org/abs/2612.01744" target="_blank" rel="noopener noreferrer" data-cite="5. Context Clash：跨工具编码Agent指令冲突的轻量级检测器普及度与局限性｜arXiv cs.AI">5</a>
- **跨工具编码指令冲突的轻量级检**：Context Clash研究估计了跨工具编码Agent指令冲突的发生频率，并测试了轻量级检测器区分冲突与合法指导的能力。 <a class="cite" href="https://arxiv.org/abs/2612.00485" target="_blank" rel="noopener noreferrer" data-cite="4. Context Clash：跨工具编码Agent指令冲突的轻量级检测器普及度与局限性｜arXiv cs.AI">4</a>

## 参考来源

- <span id="ref-1">1.</span> <a href="https://huggingface.co/papers/2611.35121" target="_blank" rel="noopener noreferrer">决策模型作为重排序器：以低成本匹配商业重排序API｜Hugging Face 论文</a>
- <span id="ref-2">2.</span> <a href="https://arxiv.org/abs/2612.00411" target="_blank" rel="noopener noreferrer">Formal Claw：通过验证基础协议实现可靠的Agent通信｜arXiv cs.AI</a>
- <span id="ref-3">3.</span> <a href="https://arxiv.org/abs/2612.00963" target="_blank" rel="noopener noreferrer">Smart Grid Bench：基于MCP的智能电网变压器操作工业Agent基准测试｜arXiv cs.AI</a>
- <span id="ref-4">4.</span> <a href="https://arxiv.org/abs/2612.00485" target="_blank" rel="noopener noreferrer">Context Clash：跨工具编码Agent指令冲突的轻量级检测器普及度与局限性｜arXiv cs.AI</a>
- <span id="ref-5">5.</span> <a href="https://arxiv.org/abs/2612.01744" target="_blank" rel="noopener noreferrer">Context Clash：跨工具编码Agent指令冲突的轻量级检测器普及度与局限性｜arXiv cs.AI</a>
- <span id="ref-6">6.</span> <a href="https://arxiv.org/abs/2612.01881" target="_blank" rel="noopener noreferrer">Enterprise Sim：AI Agent可靠性的交易式训练与基准测试环境｜arXiv cs.AI</a>
- <span id="ref-7">7.</span> <a href="https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/" target="_blank" rel="noopener noreferrer">NVIDIA的Justin Boitano：构建安全可靠代理的技术基础｜NVIDIA Generative …</a>
- <span id="ref-8">8.</span> <a href="https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history" target="_blank" rel="noopener noreferrer">谷歌允许用户选择退出AI训练而不丢失搜索历史｜The Verge AI</a>
- <span id="ref-9">9.</span> <a href="https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/" target="_blank" rel="noopener noreferrer">现在你可以通过对话使用Claude来操作Apple Watch｜TechCrunch AI</a>
- <span id="ref-10">10.</span> <a href="https://aitntnews.com/newDetail.html?newId=31822" target="_blank" rel="noopener noreferrer">一次对话上线：开源大模型 0-day 部署实践——华为云 Model Arts × 昇腾 NPU 上的 v LLM-Ascend 部署 Skill 工程落地｜AITNT 资讯</a>
- <span id="ref-11">11.</span> <a href="https://aitntnews.com/newDetail.html?newId=31825" target="_blank" rel="noopener noreferrer">对话 i Lands 唐垲鑫：别人在做 Agent 社交网络，我们在做一个 Agent 经济体｜AITNT 资讯</a>
- <span id="ref-12">12.</span> <a href="https://aitntnews.com/newDetail.html?newId=31845" target="_blank" rel="noopener noreferrer">AI首次自己造出数学新理论！OpenAI给张量「定价」，挑战六大课题｜AITNT 资讯</a>
- <span id="ref-13">13.</span> <a href="https://aitntnews.com/newDetail.html?newId=31828" target="_blank" rel="noopener noreferrer">「中国AI for Science双子星」诞生，一年超7亿融资断崖领跑！｜AITNT 资讯</a>
- <span id="ref-14">14.</span> <a href="https://aitntnews.com/newDetail.html?newId=31842" target="_blank" rel="noopener noreferrer">超40亿融资创纪录！Ocean Base要破企业AI最难的「数据关」｜AITNT 资讯</a>
