<div align="center">

# Causal Self Forcing

### Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation

[Jingyang Ou](https://jingyangou.github.io/), [Ziheng Chen](https://openreview.net/profile?id=~Ziheng_Chen10), [Hongzhou Zhu](https://zhuhz22.github.io/), [Liangyu Yuan](https://openreview.net/profile?id=~Liangyu_Yuan1), [Yicheng Ji](https://zju-jiyicheng.github.io/), [Wenbo Su](https://openreview.net/profile?id=~Wenbo_Su2), [Bo Zheng](https://openreview.net/profile?id=~Bo_Zheng5), [Chongxuan Li](https://zhenxuan00.github.io/)

[![Project Page](https://img.shields.io/badge/Project-Page-1f978c.svg)](https://jingyangou.github.io/Causal-Self-Forcing-Demo/) [![arXiv](https://img.shields.io/badge/arXiv-2611.38678-b31b1b.svg)](https://arxiv.org/abs/2611.38678) [![HF Papers](https://img.shields.io/badge/%F0%9F%A4%97-HF%20Papers-yellow)](https://huggingface.co/papers/2611.38678) [![Watch on YouTube](https://img.shields.io/badge/YouTube-Video-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=SLS9DVcOQ1U)

<a href="https://www.youtube.com/watch?v=SLS9DVcOQ1U">
  <img src="assets/youtube_cover.jpg" width="100%" alt="Watch Causal Self Forcing on YouTube">
</a>

</div>

<!-- ## News

- **2026.11.28**: Paper released on [arXiv](https://arxiv.org/abs/2611.38678). -->

## Overview

Few-step autoregressive video world models are mostly distilled with Distribution Matching Distillation (DMD) from **bidirectional teachers**, which are architecturally mismatched with their causal students. **Causal teachers** avoid this mismatch, yet have so far yielded weaker students, a gap commonly attributed to their own poor sampling: errors accumulate over autoregressive generation and are thought to pass on to the student. But in DMD the causal teacher never generates videos; it only **scores** student rollouts. Whereas sampling on clean context accumulates errors, scoring does not have to: such error propagation can be substantially mitigated if the teacher avoids scoring student rollouts under a clean yet drifted context. **Causal Self Forcing (CSF)** therefore lets a Diffusion-Forcing (DF) teacher score on-policy rollouts under a heavily noised history, where rollout errors are masked rather than propagated.

## Method

<p align="center">
  <img src="assets/method_overview.png" width="100%" alt="Overview of Causal Self Forcing">
</p>

- **Stage 1 · Causal DF Training.** Camera control and causal Diffusion Forcing are jointly trained on top of a pretrained bidirectional video model.
- **Stage 2 · Symmetric DMD.** The frozen teacher, the critic and the few-step student are all initialized from the Stage 1 checkpoint. In each generator update step:
  1. **Rollout**: the few-step causal student generates a video on its own clean history.
  2. **Diffuse**: every block gets high noise from the DF training schedule.
  3. **Score**: the frozen DF teacher and the critic score all blocks in one block-causal pass.
  4. **Update**: the per-block score difference updates the student (the critic is updated in alternation).

## Results

Selected results from the paper's WBench navigation comparison. All students are distilled on the same Wan2.2-5B backbone.

| Method         | Teacher       | Overall ↑ | Quality ↑ | Consistency ↑ | Interaction ↑ | Setting ↑ | Physical ↑ |
| -------------- | ------------- | :-------: | :-------: | :-----------: | :-----------: | :-------: | :--------: |
| CausVid        | bidirectional |   70.9    |   75.0    |     76.6      |     78.2      |   76.9    |    48.0    |
| Self Forcing   | bidirectional |   72.8    |   76.2    |     76.6      |     81.0      |   75.5    |    54.8    |
| Full CMD       | causal        |   72.3    |   76.6    |     78.1      |     80.0      |   76.6    |    50.1    |
| **CSF (ours)** | causal        | **75.7**  | **78.5**  |   **81.7**    |   **82.8**    | **77.1**  |  **58.6**  |

## Release Plan

- [x] Paper
- [ ] Inference code
- [ ] Model weights
- [ ] Training code (Stage 1 causal DF training and Stage 2 CSF distillation)

## Acknowledgement

This work builds on [Wan2.2](https://github.com/Wan-Video/Wan2.2), [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) and [SolarWM](https://github.com/Junchao-cs/SolarWM). We thank the authors for releasing their code and models.

## Community

Welcome to join our WeChat group for discussions on Causal Self Forcing and interactive video world models:

<p align="center">
  <img src="assets/wechat_group.jpg" width="260" alt="Causal Self Forcing WeChat Group QR Code">
</p>

## Citation

```bibtex
@article{ou2026csf,
  title   = {Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers
             in Interactive Video Model Distillation},
  author  = {Ou, Jingyang and Chen, Ziheng and Zhu, Hongzhou and Yuan, Liangyu
             and Ji, Yicheng and Su, Wenbo and Zheng, Bo and Li, Chongxuan},
  journal = {arXiv preprint arXiv:2611.38678},
  year    = {2026}
}
```
