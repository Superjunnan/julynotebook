---
title: "AI晚报 · 12.05 周六"
date: 2026-12-05 19:40:00
description: "今日主线：\n- DeepSeek提出循环Transformer架构显著降低显存占用\n- 同时，AI在隐私调查、音乐创作及游戏开发等领域持续突破"
categories: [每日资讯]
tags: [人工智能, 每日资讯, AI 晚报, 国内AI]
digest_edition: evening
digest_region: domestic
---

> 今日候选总数：53 条

> 主线：DeepSeek提出循环Transformer架构显著降低显存占用，Anthropic与OpenAI联合披露互联网密码学弱点，OpenAI年收入达500亿美元。同时，AI在隐私调查、音乐创作及游戏开发等领域持续突破，引发市场与政策层面的广泛关注。

## 重点资讯

### 01 · Anthropic与OpenAI发现互联网密码学底层数学弱点

Anthropic和OpenAI在测试未发布模型时，分别发现保护互联网的某些密码学存在底层数学弱点。这些弱点一直存在，但此次发现促使研究人员向美国政府报告，并正在密切合作以负责任地推进披露。声明强调，这些发现不影响NIST的后量子密码标准，且对公众不构成即时威胁。此次发现虽引发关注，但未对现有安全标准构成实质性冲击。

参考：<a class="cite" href="https://www.anthropic.com/news/joint-statement-cryptography" target="_blank" rel="noopener noreferrer" data-cite="1. Anthropic和OpenAI关于密码学最新进展的联合声明｜Anthropic News">1</a>

### 02 · DeepSeek循环Transformer将KV缓存占用降至1/36.8

加州大学圣迭戈分校、清华大学和南京大学等机构在DeepSeek V4.1-Flash架构上提出循环Transformer方案，将编码器18层圈成循环块，连续运行8轮。实测显示，该方法将每个Token的全局KV缓存占用降至传统方案的1/36.8，在4张GB200 GPU上成功承载38个128K请求，而传统方案连1个请求都无法放入。在8K输入、1K输出的并发测试中，新方案峰值吞吐达到传统基线的3.6倍。

参考：<a class="cite" href="https://www.qbitai.com/2026/12/515552.html" target="_blank" rel="noopener noreferrer" data-cite="4. DeepSeek爆改成循环Transformer！4张GPU就能循环8轮｜量子位">4</a>

### 03 · OpenAI年收入约500亿美元，新模型发布后增长未达预期。

据华尔街日报报道，OpenAI截至11月的年化收入约为500亿美元，与两个月前基本持平。这表明其季度收入增长未达预期。值得注意的是，OpenAI于11月17日推出了旗舰模型的新版本，但收入未立即出现显著提升，这可能暗示新模型的市场接受速度不及预期。收入增长放缓可能反映出新模型的市场渗透率面临挑战。

参考：<a class="cite" href="https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/" target="_blank" rel="noopener noreferrer" data-cite="2. OpenAI年收入据报徘徊在500亿美元｜TechCrunch AI">2</a>

## 其他快讯

- **01 · 英伟达推迟提交10-Q财报，称董事会仍在调查CEO黄仁勋相关丑闻。**：英伟达官方错过了提交季度10-Q财报的常规截止日期，CFO Colette Kress提交了延迟 filing 通知。延迟原因被归咎于董事会仍在调查CEO黄仁勋与Megaspeed前高管之间的丑闻，后者涉嫌向中国走私芯片。（参考：<a class="cite" href="https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/" target="_blank" rel="noopener noreferrer" data-cite="3. 在新的SEC文件中，英伟达指责其高管，黄仁勋调查继续｜TechCrunch AI">3</a>）
- **02 · 谷歌与Unity合作推出Unity Spark AI游戏创作平台。**：谷歌与Unity宣布合作，推出AI原生游戏创作平台Unity Spark。该平台允许用户通过浏览器端编辑器创建3D游戏，支持AI辅助搭建场景、调整物体属性，并可直接发布至谷歌Playground。Unity Spark结合了Unity的游戏引擎与素材生态，并引入Agent功能。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31930" target="_blank" rel="noopener noreferrer" data-cite="5. 谷歌加码AI游戏，联手打造3 D创作平台Unity Spark｜AITNT 资讯">5</a>）
- **03 · 抖音开放CLI工具，AI助手可辅助视频发布与账号运营。**：抖音开放平台现已提供抖音CLI（命令行工具）及配套Skill。接入后，AI助手可直接连接抖音账号，支持视频发布、评论互动、制作AI互动作品及创建专属AI分身等功能。AI可分析账号历史作品、撰写标题标签并一键发布，还能搜索站内内容进行选题调研。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31932" target="_blank" rel="noopener noreferrer" data-cite="6. 快讯丨抖音刚刚开放 CLI，AI 助手可以帮你发视频、配分身了！｜AITNT 资讯">6</a>）
- **04 · AI生成歌曲《Rubberz》登顶Billboard Hot 100，播放量超3500万。**：美国说唱歌手Fenix Flexin发行的单曲《Rubberz》成为首支被确认由AI生成的入榜歌曲。该曲在Spotify播放量已超过3500万次，Treblo平台在改名后两周内下载量达18万次。尽管Fenix最初否认使用AI，但制作人Medasin通过技术拆解证实了这一点。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31933" target="_blank" rel="noopener noreferrer" data-cite="7. 杀入Billboard，单曲播放量3500万次，4人团队小众App正凭“免费无限”改写AI音乐？｜AITNT 资讯">7</a>）
- **05 · AI智能体仅需16美元即可完成专业私家侦探级别的个人画像调查。**：苏黎世联邦理工学院等机构发布研究论文，展示AI智能体在个人画像调查方面的能力。研究团队让AI对约140人进行调查，生成平均包含12800个单词和12张照片的详细档案，成本约100美元。AI仅花费16美元，就达到了专业私家侦探近300美元的调查成绩，甚至能发现当事人隐藏的个人秘密。（参考：<a class="cite" href="https://aitntnews.com/newDetail.html?newId=31927" target="_blank" rel="noopener noreferrer" data-cite="8. AI 已经能「开盒」所有人｜AITNT 资讯">8</a>）
- **06 · 56%的选民认为AI和数据中心是国会选举的关键因素。**：NBC民调显示，56%的选民认为AI和数据中心是影响其国会投票的关键或重要因素。民主党投入超过1亿美元广告，将共和党描绘为对AI公司过于迁就，以回应公众对AI就业影响及数据中心能源需求的担忧。（参考：<a class="cite" href="https://www.siliconvalley.com/2026/12/05/walters-artificial-intelligence-fears-and-profits-play-yin-and-yang-roles-in-california-politics/" target="_blank" rel="noopener noreferrer" data-cite="14. Walters: 人工智能恐惧与利润在加州政治中扮演阴阳角色｜SiliconValley.com">14</a>）

## 核心论文

- **用于完成全长度游戏的开放通用智能体**：Lumine 2是一个开放通用智能体，能实时完成现代全长度AAA游戏，并从原始像素直接映射到键盘鼠标操作。它结合了24秒近期历史与多分钟情节历史，采用自定义Sliding-And-Sawtooth Hybrid (SASH) 推理引擎，在单张消费级RTX 5090 GPU上实现实时运行。 <a class="cite" href="https://huggingface.co/papers/2612.02332" target="_blank" rel="noopener noreferrer" data-cite="12. Lumine 2: 用于完成全长度AAA游戏的开放通用智能体｜Hugging Face 论文">12</a>
- **迈向可信的自主研究智能体**：Copanion旨在构建可信的自主研究智能体，提出自我改进、可审计性和人类能动性三大核心原则，以解决当前系统在局部探索停滞、产生幻觉及难以评估进展等问题。 <a class="cite" href="https://huggingface.co/papers/2612.04936" target="_blank" rel="noopener noreferrer" data-cite="13. Copanion: 迈向可信的自主研究智能体｜Hugging Face 论文">13</a>
- **信号而非裁决**：PrismGuard是一个基于结构化风险信号而非单一裁决的运行时保护框架，旨在解决工具使用智能体在多步骤工作流中因上下文处理与裁决生成耦合导致的误报与约束丢失问题。 <a class="cite" href="https://huggingface.co/papers/2612.06137" target="_blank" rel="noopener noreferrer" data-cite="10. 信号而非裁决：工具使用智能体的有状态运行时保护｜Hugging Face 论文">10</a>
- **通过权重空间编辑提取可组合技能**：SkillVec通过权重空间编辑从独立训练的LoRA适配器中提取可组合技能表示，解决了直接组合LoRA适配器时出现的负干扰问题，使通用LLM智能体能更有效地执行需要结合多种专业能力的复杂任务。 <a class="cite" href="https://huggingface.co/papers/2612.02295" target="_blank" rel="noopener noreferrer" data-cite="11. Skill Vec: 通过权重空间编辑提取可组合技能｜Hugging Face 论文">11</a>
- **学习聚焦于重要事物**：ZoomLynx提出一种结构化观察过程，使视觉语言模型能够主动推理并寻找局部证据，通过自适应缩放和反馈验证来纠正定位错误，避免重复调用无信息的缩放操作。 <a class="cite" href="https://huggingface.co/papers/2611.40816" target="_blank" rel="noopener noreferrer" data-cite="9. Zoom Lynx: 学习聚焦于重要事物｜Hugging Face 论文">9</a>
- **透过眩光：用于眼镜反光去除的**：该研究提出了一种多源基准和眼动自适应像素均值流方法，用于去除眼镜反光。它解决了从轻微光度污染到严重眼部遮挡的反射问题，能够在不改变身份或自然外观的情况下进行选择性校正和重建。 <a class="cite" href="https://huggingface.co/papers/2610.10703" target="_blank" rel="noopener noreferrer" data-cite="15. 透过眩光：用于眼镜反光去除的多源基准和眼动自适应像素均值流｜Hugging Face 论文">15</a>

## 参考来源

- <span id="ref-1">1.</span> <a href="https://www.anthropic.com/news/joint-statement-cryptography" target="_blank" rel="noopener noreferrer">Anthropic和OpenAI关于密码学最新进展的联合声明｜Anthropic News</a>
- <span id="ref-2">2.</span> <a href="https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/" target="_blank" rel="noopener noreferrer">OpenAI年收入据报徘徊在500亿美元｜TechCrunch AI</a>
- <span id="ref-3">3.</span> <a href="https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/" target="_blank" rel="noopener noreferrer">在新的SEC文件中，英伟达指责其高管，黄仁勋调查继续｜TechCrunch AI</a>
- <span id="ref-4">4.</span> <a href="https://www.qbitai.com/2026/12/515552.html" target="_blank" rel="noopener noreferrer">DeepSeek爆改成循环Transformer！4张GPU就能循环8轮｜量子位</a>
- <span id="ref-5">5.</span> <a href="https://aitntnews.com/newDetail.html?newId=31930" target="_blank" rel="noopener noreferrer">谷歌加码AI游戏，联手打造3 D创作平台Unity Spark｜AITNT 资讯</a>
- <span id="ref-6">6.</span> <a href="https://aitntnews.com/newDetail.html?newId=31932" target="_blank" rel="noopener noreferrer">快讯丨抖音刚刚开放 CLI，AI 助手可以帮你发视频、配分身了！｜AITNT 资讯</a>
- <span id="ref-7">7.</span> <a href="https://aitntnews.com/newDetail.html?newId=31933" target="_blank" rel="noopener noreferrer">杀入Billboard，单曲播放量3500万次，4人团队小众App正凭“免费无限”改写AI音乐？｜AITNT 资讯</a>
- <span id="ref-8">8.</span> <a href="https://aitntnews.com/newDetail.html?newId=31927" target="_blank" rel="noopener noreferrer">AI 已经能「开盒」所有人｜AITNT 资讯</a>
- <span id="ref-9">9.</span> <a href="https://huggingface.co/papers/2611.40816" target="_blank" rel="noopener noreferrer">Zoom Lynx: 学习聚焦于重要事物｜Hugging Face 论文</a>
- <span id="ref-10">10.</span> <a href="https://huggingface.co/papers/2612.06137" target="_blank" rel="noopener noreferrer">信号而非裁决：工具使用智能体的有状态运行时保护｜Hugging Face 论文</a>
- <span id="ref-11">11.</span> <a href="https://huggingface.co/papers/2612.02295" target="_blank" rel="noopener noreferrer">Skill Vec: 通过权重空间编辑提取可组合技能｜Hugging Face 论文</a>
- <span id="ref-12">12.</span> <a href="https://huggingface.co/papers/2612.02332" target="_blank" rel="noopener noreferrer">Lumine 2: 用于完成全长度AAA游戏的开放通用智能体｜Hugging Face 论文</a>
- <span id="ref-13">13.</span> <a href="https://huggingface.co/papers/2612.04936" target="_blank" rel="noopener noreferrer">Copanion: 迈向可信的自主研究智能体｜Hugging Face 论文</a>
- <span id="ref-14">14.</span> <a href="https://www.siliconvalley.com/2026/12/05/walters-artificial-intelligence-fears-and-profits-play-yin-and-yang-roles-in-california-politics/" target="_blank" rel="noopener noreferrer">Walters: 人工智能恐惧与利润在加州政治中扮演阴阳角色｜SiliconValley.com</a>
- <span id="ref-15">15.</span> <a href="https://huggingface.co/papers/2610.10703" target="_blank" rel="noopener noreferrer">透过眩光：用于眼镜反光去除的多源基准和眼动自适应像素均值流｜Hugging Face 论文</a>
