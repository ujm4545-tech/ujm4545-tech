# Yunseok Kang

I study how devices can learn together under communication and energy constraints. My work explores which clients should transmit, which updates are useful, and how much local training each device should perform.

## Personal Research

### [EnergyHTFL](https://github.com/ujm4545-tech/EnergyHTFL) · NeurIPS 2026

**Energy Is All We Need: Beyond FLOPs in Model-Heterogeneous Federated Learning**

Different model architectures can use very different amounts of energy for the same computation budget. This project combines structured pruning with local training schedules guided by measured GPU energy and prototype alignment.

[Code and experiments](https://github.com/ujm4545-tech/EnergyHTFL) · [Conference poster](https://neurips.cc/virtual/2026/poster/151795)

### [LS-DCS](https://github.com/ujm4545-tech/LS-DCS) · IEEE Access 2025

**Low-Similarity Client Sampling for Decentralized Federated Learning**

In clusters of similar clients, many updates point in the same direction. Each client uses a classifier-layer comparison to decide whether to share its update. A reset restores participation when too few members transmit.

[Reimplementation](https://github.com/ujm4545-tech/LS-DCS) · [Framework](https://github.com/ujm4545-tech/LS-DCS/blob/main/assets/framework.svg) · [Paper](https://doi.org/10.1109/ACCESS.2025.3615459)

### [DDFL](https://github.com/ujm4545-tech/DFL-Random-Access) · IEEE Wireless Communications Letters 2024

**Decentralized Federated Learning Over Random Access Channel**

How can devices train a shared model when their transmissions collide? Each device uses its local class counts to decide whether to compete for the channel, then adjusts its access probability as other devices finish transmitting.

[Reimplementation](https://github.com/ujm4545-tech/DFL-Random-Access) · [Framework](https://github.com/ujm4545-tech/DFL-Random-Access/blob/main/assets/framework.svg) · [Paper](https://doi.org/10.1109/LWC.2024.3458920)
