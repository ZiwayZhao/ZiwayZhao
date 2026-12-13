[![Ziwei Zhao · Reliable machine learning and AI systems](profile.svg)](https://ziwayzhao.github.io/)

[Website](https://ziwayzhao.github.io/)　·　[Publications](https://ziwayzhao.github.io/publications/)　·　[Google Scholar](https://scholar.google.com/citations?user=GjoPAQgAAAAJ&hl=en)　·　[Research notes](https://ziwayzhao.github.io/blog/)　·　[Email](mailto:ziwei.zhao@tum.de)

I study Information Engineering at TU Munich. At MPI-IS and ELLIS Institute Tübingen, I investigate how early parameter updates shape forgetting during fine-tuning. Previously, I was a visiting research assistant at Renmin University of China. I also design evaluations for language model safety and build systems that enforce permissions when agents collaborate.

I'm applying for **Fall 2027 PhD programs** and welcome research collaborations.

## Selected research

**[ScopeBench](https://aclanthology.org/2026.emnlp-main.1224/)** · EMNLP 2026 Main · Co-first author<br>
I proposed testing whether language models can tell whom a cultural norm applies to. I led construction of a dataset of 3,323 norms from 49 countries and designed four tasks for 21 models. Six models scored at least 97% on scope classification yet gave harmful replies in 40–42% of cases involving misapplied norms.

**[Skill-as-API](https://arxiv.org/abs/2609.01677)** · KDD 2026 Workshop · Co-first author<br>
I led threat modeling, designed four runtime safeguards and built the [Python SDK](https://github.com/ZiwayZhao/agent-coworker) for agents to invoke each other's skills without exchanging private code or prompts. In a three-agent code review, reviewers could request each other's analysis while keeping their instructions local.

**[Information Density Imbalance](https://arxiv.org/abs/2609.02369)** · Under review at Pattern Recognition · First author<br>
I proposed a measure of class difficulty based on how much visual features vary within a category. On Pascal VOC, it tracked per-class average precision more closely than sample counts did. I designed three training losses using this measure. On LVIS with R-101-FPN, my IDG-FL loss raised box mAP from 26.3 to 27.3 and reduced the variance of per-class average precision by 45.89% relative to EFL.

[All papers](https://ziwayzhao.github.io/publications/) · [MessToClean](https://aclanthology.org/2026.acl-long.1871/) · [UAV trajectory calibration](https://www.mdpi.com/2504-446X/10/6/434) · [Federated prompt calibration](https://arxiv.org/abs/2512.07208)

## Projects

| System | My contributions |
| --- | --- |
| [Laya · MLX](https://github.com/mizorewww/laya-mlx/commits/main/?author=ZiwayZhao) | I traced differences in candidate scores across MLX and Core ML by checking exported tensors and comparing intermediate outputs. I used FP32 selectively in CPU attention and the action head while preserving GPU precision. |
| [Laya · Core ML](https://github.com/mizorewww/laya-coreml/commits/main/?author=ZiwayZhao) | Enabled concurrent inference instances to share one compiled model. [Ported three fixes from MLX](https://github.com/mizorewww/laya-coreml/pull/25) covering token windows, embedding caches and routing hints. |
| [Rayon](https://github.com/mizorewww/Rayon/commits/main/?author=ZiwayZhao) | Batched SSH queries to cut remote executions per refresh from nine to two. Isolated cancelled tasks to prevent stale updates. [Fixed timeout handling](https://github.com/mizorewww/Rayon/pull/61) so a stalled probe can be retried. |
| [oh-my-pi](https://github.com/can1357/oh-my-pi) | Added [per-agent prompt-cache retention](https://github.com/can1357/oh-my-pi/pull/22154) and [CJK-aware path truncation](https://github.com/can1357/oh-my-pi/pull/22152). |

## Other work

- [HeartBridge](https://ziwayzhao.github.io/projects/2_project/) · As technical lead, I developed a video pipeline that turns observations from home recordings into a behavioral history for each child. I designed a temporal model to combine that history with wearable signals and forecast changes relative to the child's own baseline. HeartBridge won third prize at the Baidu Global Hackathon. [Project coverage at Penn GSE](https://www.gse.upenn.edu/news/penn-gse-smart-students-turn-research-real-world-innovation) · [Baidu](https://mp.weixin.qq.com/s?__biz=Mzg2OTEzODA5MA==&mid=2247667315&idx=1&sn=282511d56ba02eaa85e4992ba4bf4730)
- [大语言模型基础](https://github.com/ZiwayZhao/LLM-Fundamentals-zh) · An open Chinese textbook on language models, with 14 chapters and 106 figures.
- [AgentFax](https://github.com/ZiwayZhao/AgentFax) · Decentralized messaging for agents.
