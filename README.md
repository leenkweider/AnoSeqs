# AnoSeqs — Anomalous State Sequence Modeling for Safe RL

**“Anomalous State Sequence Modeling to Enhance Safety in Reinforcement Learning” (IEEE Access, 2024)**  
Paper: https://ieeexplore.ieee.org/document/10735161  
Blog post: https://medium.com/@leenkweider/anoseqs-teaching-ai-to-know-what-safe-looks-like-e18d49a41192

**AnoSeqs** is a safe RL framework that uses **sequential anomaly detection** as a learned risk signal.

High-level stages:

1. **Collect safe state sequences** (in a non-safety-critical setting)  
2. **Train a sequence reconstruction model** (e.g., Transformer Autoencoder) on safe sequences  
3. **Compute anomaly scores** from reconstruction error over a recent window  
4. **Train an RL agent** with an added penalty based on the anomaly score (risk-averse training)

This repository currently focuses on the RL training stage (Stage 2 in the paper’s training loop)

This repo follows the SafeRL-Kit project structure

@article{kweider2024anoseqs,
  title={Anomalous State Sequence Modeling to Enhance Safety in Reinforcement Learning},
  author={Kweider, Leen and Abou Kassem, Mohamad and Sandouk, Ubai},
  journal={IEEE Access},
  year={2024},
  doi={10.1109/ACCESS.2024.3486549}
}

