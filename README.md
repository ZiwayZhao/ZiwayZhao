[![Ziwei Zhao · Reliable machine learning and AI systems](profile.svg)](https://ziwayzhao.github.io/)

[Website](https://ziwayzhao.github.io/)　·　[Publications](https://ziwayzhao.github.io/publications/)　·　[Google Scholar](https://scholar.google.com/citations?user=GjoPAQgAAAAJ&hl=en)　·　[Research notes](https://ziwayzhao.github.io/blog/)　·　[Email](mailto:ziwei.zhao@tum.de)

I study Information Engineering at **TU Munich**. For my bachelor's thesis at **MPI-IS and ELLIS Institute Tübingen**, I study how to measure forgetting after fine-tuning. Previously, I was a visiting student at **Renmin University of China**.

**How much can we infer from a model's score?** I investigate how evaluation choices affect what we conclude about a model, from the safety of its replies to the knowledge it retains. I also build tools for checking what happens when agents use other people's code.

I'm applying for **Fall 2027 PhD programs** and welcome research collaborations.

## Selected research

**[ScopeBench](https://aclanthology.org/2026.emnlp-main.1224/)** · EMNLP 2026 Main · Co-first author<br>
I helped build a dataset of 3,323 norms from 49 countries and design tasks for 21 language models. Six models scored at least 97% on scope classification yet gave harmful replies to 40–42% of statements that misapplied a norm.

**[Skill-as-API](https://arxiv.org/abs/2609.01677)** · KDD 2026 Workshop · Co-first author<br>
I led threat modeling, designed four layers of access control with my collaborators, and led development of the [Python SDK](https://github.com/ZiwayZhao/agent-coworker). Three agents reviewed a pull request while keeping their own analysis prompts private.

**[Information Density Imbalance](https://arxiv.org/abs/2609.02369)** · Under review at Pattern Recognition · First author<br>
I used feature covariance to measure class difficulty in object detection. On LVIS, reweighting with this signal reduced the variance of per-class AP by up to 45.89% relative to EFL.

[All papers](https://ziwayzhao.github.io/publications/) · [MessToClean](https://aclanthology.org/2026.acl-long.1871/) · [UAV trajectory calibration](https://www.mdpi.com/2504-446X/10/6/434) · [Federated prompt calibration](https://arxiv.org/abs/2512.07208)

## Open-source engineering

| System | My contributions |
| --- | --- |
| [Laya · MLX](https://github.com/mizorewww/laya-mlx/commits/main/?author=ZiwayZhao) | Verified exported weights, used FP32 intermediates for CPU attention and action heads, and isolated native inference tests. |
| [Laya · Core ML](https://github.com/mizorewww/laya-coreml/commits/main/?author=ZiwayZhao) | Worked on Neural Engine conversion and paired energy benchmarks. [Ported three fixes from MLX](https://github.com/mizorewww/laya-coreml/pull/25) covering token windows, embedding caches and routing hints. |
| [Rayon](https://github.com/mizorewww/Rayon/commits/main/?author=ZiwayZhao) | Reduced remote executions per monitor refresh from nine to two. [Fixed timeout handling](https://github.com/mizorewww/Rayon/pull/61) so a stalled probe can be retried. |
| [oh-my-pi](https://github.com/can1357/oh-my-pi) | Added [per-agent prompt-cache retention](https://github.com/can1357/oh-my-pi/pull/22154) and [CJK-aware path truncation](https://github.com/can1357/oh-my-pi/pull/22152). |

## Other work

- [HeartBridge](https://ziwayzhao.github.io/projects/2_project/) · Technical lead on a home-video analysis prototype for families of children with autism. Third prize at the Baidu Global Hackathon.
- [大语言模型基础](https://github.com/ZiwayZhao/LLM-Fundamentals-zh) · An open Chinese textbook on language models, with 14 chapters and 106 figures.
- [AgentFax](https://github.com/ZiwayZhao/AgentFax) · Decentralized messaging for agents.
