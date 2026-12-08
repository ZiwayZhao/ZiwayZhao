<h2 align="center">Ziwei (Ziway) Zhao</h2>

<p align="center">
  B.Sc. Information Engineering @ <a href="https://www.tum.de/en/">TU Munich</a> · Visiting student @ <a href="http://ai.ruc.edu.cn/english/index.htm">GSAI, Renmin University of China</a> (2025)
</p>

<p align="center">
  <a href="https://ziwayzhao.github.io"><img src="https://img.shields.io/badge/Homepage-ziwayzhao.github.io-2f6fde?style=flat-square" alt="Homepage"></a>
  <a href="https://scholar.google.com/citations?user=GjoPAQgAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="mailto:ziwei.zhao@tum.de"><img src="https://img.shields.io/badge/Email-ziwei.zhao%40tum.de-555?style=flat-square" alt="Email"></a>
</p>

I want machine-learning models to stay **reliable under imperfect data and distribution shift**: measure where they fail, give their predictions statistically valid guarantees, and carry those guarantees into the systems built on top of them.

- **Evaluation** — safety and cultural-norm evaluation of LLMs; evaluation protocols for parameter-efficient fine-tuning
- **Calibration & fairness** — long-tailed and federated learning, uncertainty calibration
- **Agentic systems** — confidential multi-agent coordination, agent safety

Applying to **Ph.D. programs for Fall 2027**.

### Selected publications

- **ScopeBench: Evaluating Cultural Norm Scope Awareness in LLMs** — *EMNLP 2026 Main*
- **MessToClean: Evidence-Grounded Structure-Preserving Reconstruction for Real-World Degraded Exam Paper Images** — *ACL 2026 Main*
- **Skill-as-API: Confidential Multi-Agent Coordination for Agentic Software Engineering** — *KDD 2026 Workshop* · code: [agent-coworker](https://github.com/ZiwayZhao/agent-coworker)
- **Uncertainty-Calibrated UAV Trajectory Prediction for Beam Management in UAV-Assisted ISAC** — *Drones, 2026*
- **Geometric Prior-Guided Federated Prompt Calibration** — [arXiv:2512.07208](https://arxiv.org/abs/2512.07208)
- **Information Density Imbalance in Visual Object Detection** — under review at *Pattern Recognition* (first author)

Full list with PDFs: [homepage](https://ziwayzhao.github.io/publications/) · [publications repo](https://github.com/ZiwayZhao/publications)

### Projects

| Project | |
|---|---|
| [**agent-coworker**](https://github.com/ZiwayZhao/agent-coworker) | Skill-as-API: agents call each other's skills over XMTP without exposing code. E2E encrypted, revocable trust, async delegation, zero dependencies. |
| [**LLM-Fundamentals-zh**](https://github.com/ZiwayZhao/LLM-Fundamentals-zh) | 大语言模型基础 — an open Chinese textbook on LLM fundamentals: 14 chapters, 255 pages, 106 figures. |
| [**AgentFax**](https://github.com/ZiwayZhao/AgentFax) | Decentralized agent-to-agent messaging infrastructure. |

### Open-source contributions

| Repository | Contribution | Status |
|---|---|---|
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) — coding-agent harness | Status-line path segment can keep the head of the path (`truncate: "end"`), CJK-width aware ([#22152](https://github.com/can1357/oh-my-pi/pull/22152)) | merged |
| | Forward retry start/end events to ACP clients ([#22153](https://github.com/can1357/oh-my-pi/pull/22153)) | in review |
| | Per-agent prompt-cache retention overrides for subagents ([#22154](https://github.com/can1357/oh-my-pi/pull/22154)) | in review |
| [mizorewww/laya-coreml](https://github.com/mizorewww/laya-coreml) — on-device typed decisions | Port window-token integrity, embedding-cache invalidation and Agno remote-hint fixes from the MLX port ([#25](https://github.com/mizorewww/laya-coreml/pull/25)) | in review |
| [mizorewww/Rayon](https://github.com/mizorewww/Rayon) — SSH client & server monitor | A status round that times out (e.g. a hung NFS mount under `df`) is retried instead of marking the server unavailable ([#61](https://github.com/mizorewww/Rayon/pull/61)) | in review |
