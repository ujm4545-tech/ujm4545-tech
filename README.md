# Yunseok Kang

I'm a Ph.D. student in [S3Lab](https://sec.pusan.ac.kr/sec/index.do) at **Pusan National University**. I study how to protect sensitive data during AI model training. My current research focuses on confidential computing for cloud-based training and privacy-preserving federated learning.

## Education

| Period | Program at Pusan National University | Research group |
| :--- | :--- | :--- |
| 2026–Present | Ph.D. student | [S3Lab](https://sec.pusan.ac.kr/sec/17592/subview.do) |
| 2024–2026 | M.S. in Electrical and Electronics Engineering | WCCL (now [IADL](https://jaeyoung-song.github.io/)) |
| 2018–2024 | B.S. in Electronics Engineering | — |

## Personal Research

My work on federated learning explores when devices should transmit over a shared wireless channel, which updates are worth sharing, and how much energy to spend on local training.

### [EnergyHTFL](https://github.com/ujm4545-tech/EnergyHTFL) · NeurIPS 2026

**Energy Is All We Need: Beyond FLOPs in Model-Heterogeneous Federated Learning**

**Main Track Poster** · Top-tier conference · ICORE 2026 A*

Different model architectures can use very different amounts of energy for the same computation budget. This project combines structured pruning with local training schedules guided by measured GPU energy and prototype alignment.

[Code and experiments](https://github.com/ujm4545-tech/EnergyHTFL) · [Conference poster](https://neurips.cc/virtual/2026/poster/151795)

### [LS-DCS](https://github.com/ujm4545-tech/LS-DCS) · IEEE Access 2025

**Low-Similarity Client Sampling for Decentralized Federated Learning**

**JCR Q2 · Top 36.05%** in Computer Science, Information Systems · [2024 JIF rank 93/258](https://scholar2.pusan.ac.kr/en/journals/019f8e7b-6b5e-7317-8823-58ed35f7386e)

In clusters of similar clients, many updates point in the same direction. Each client uses a classifier-layer comparison to decide whether to share its update. A reset restores participation when too few members transmit.

[Reimplementation](https://github.com/ujm4545-tech/LS-DCS) · [Framework](https://github.com/ujm4545-tech/LS-DCS/blob/main/assets/framework.svg) · [Paper](https://doi.org/10.1109/ACCESS.2025.3615459)

### [DDFL](https://github.com/ujm4545-tech/DFL-Random-Access) · IEEE Wireless Communications Letters 2024

**Decentralized Federated Learning Over Random Access Channel**

**JCR Q1 · Top 21.85%** in Telecommunications · [2023 JIF rank 26/119](https://www.cnb.uran.ru/dir_images/userfiles/files/IF_JCR%2723.pdf#page=50)

How can devices train a shared model when their transmissions collide? Each device uses its local class counts to decide whether to compete for the channel, then adjusts its access probability as other devices finish transmitting.

[Reimplementation](https://github.com/ujm4545-tech/DFL-Random-Access) · [Framework](https://github.com/ujm4545-tech/DFL-Random-Access/blob/main/assets/framework.svg) · [Paper](https://doi.org/10.1109/LWC.2024.3458920)

<sub>Journal rankings use the latest Journal Impact Factor (JIF) data available at publication. Each percentage is the journal’s rank divided by the number of journals in its category.</sub>
