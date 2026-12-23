# EIDO: Primal-Dual Spectral Learning-to-Optimize for Certified Humanoid Retargeting

**Author:** [Fangcheng Jin](https://poirotjin.github.io) · Institute of Automation, Chinese Academy of Sciences (CASIA / UCAS)  
**Status:** Preprint & Code Releasing Soon (**January 2027**)

---

## Overview

**EIDO** is a GPU-vectorized cross-morphology humanoid retargeting framework designed to simultaneously achieve strict physical feasibility, minimum-jerk dynamic trackability, and real-time throughput:

1. **Morphology-Consistent Anatomical Canonicalization** — Pairs exact bone-chain leg scaling with a skeleton-invariant mid-thoracic torso frame and nominal-pose analytic IK seeded in a smooth Sobolev space.
2. **EidoNet (Primal-Dual Spectral L2O Unroller)** — An 891k-parameter primal-dual unroller with zero-initialized Augmented-Lagrangian dual ascent, decoupled 2-channel task/constraint autograd (preventing gradient-scale drowning), and an exact differentiable 6th-order minimum-jerk spectral resolvent.
3. **Minimal Morphology-Agnostic 3-Step Safety Certifier** — Enforces hard worst-case physical feasibility invariants with 6-site coupled grounding IK.

<p align="center">
  <img src="assets/pareto_frontier.png" alt="EIDO Speed-Survival-Feasibility Frontier and Closed-Loop Fidelity" width="100%" />
</p>

## Key Results

- **Zero-Shot Cross-Benchmark Evaluation**: Evaluated with a single unified checkpoint across **6 unseen benchmarks** (1,214 clips) on **Unitree G1** and **CASBOT02**, plus 56 dedicated whole-body tracking policies trained from scratch in `mjlab` (`MuJoCo Warp`).
- **Physical Feasibility & Throughput**: Zero detected ground penetration and zero self-collision across evaluated benchmarks, at **43.6 ms/clip** on GPU.
- **Cross-Morphology & Multi-Contact Generalization**: Strong closed-loop tracking fidelity across AMASS, 100STYLE, LAFAN1, and 6-site floor-contact stress tests (feet, hands, knees).

<p align="center">
  <img src="assets/cross_morphology.png" alt="EIDO Ablation and Cross-Morphology Results" width="100%" />
</p>

## Demo Video

- Watch inline in browser: **[EIDO Retargeting Showcase (poirotjin.github.io)](https://poirotjin.github.io/#eido)**
- Direct video file in repo: [`assets/eido_demo.mp4`](assets/eido_demo.mp4)

---

## Release Roadmap

- [x] Project teaser & benchmark visual overview
- [ ] arXiv preprint (`January 2027`)
- [ ] Inference & physical feasibility evaluation suite
- [ ] Unified checkpoints (Unitree G1 / CASBOT02)

## Contact

- **Homepage:** https://poirotjin.github.io
- **Email:** `jinfangcheng2023@ia.ac.cn`
