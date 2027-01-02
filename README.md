<div align="center">

# Awesome Looped Transformers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Looped transformers reuse shared layers across multiple iterations to gain depth and expressivity without adding parameters.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-looped-transformers?color=green)](https://github.com/SajjadPSavoji/awesome-looped-transformers/commits/main)
![Entries](https://img.shields.io/badge/entries-191-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

Looped transformers reuse shared layers across multiple iterations to gain depth and expressivity without adding parameters. Recent work adds mixture-of-loops, dynamic loop counts and applications beyond language. This list tracks the papers, code, benchmarks and critiques that follow. It is rebuilt from [`data/entries.json`](data/entries.json).

## 🔥 Recently Added

- **2027-01-02** · [Lkumar209/looped-vs-coconut-depo](https://github.com/Lkumar209/looped-vs-coconut-depo) (Latent reasoning)
- **2027-01-01** · [Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer](https://arxiv.org/abs/2612.51096) (Latent reasoning)
- **2027-01-01** · [PassFlow: Serving Looped LMs One Pass at a Time](https://arxiv.org/abs/2612.49994) (Inference efficiency)
- **2027-01-01** · [davidghatley/llg-lab](https://github.com/davidghatley/llg-lab) (Training stability)
- **2027-01-01** · [Beyond Training Depth in Small Looped Transformers: When Gating Helps and When Solutions Drift](https://arxiv.org/abs/2612.49438) (Latent reasoning)
- **2027-01-01** · [spear34000/coil](https://github.com/spear34000/coil) (Inference efficiency)
- **2027-01-01** · [From Non-Local Open Spinor Dynamics to the Looped Transformer](https://github.com/evaccorp/spinor_loop_transformer) (Training stability)
- **2027-01-01** · [lmartinezai/rltforencoder](https://loganmartinez.dev/papers/gated-state-merge-looped-encoders) (Dynamic depth and halting)
- **2026-12-31** · [Loop Connections: Improving In-Context Learning with Layer-Wise Memory](https://arxiv.org/abs/2612.48093) (Training stability)
- **2026-12-31** · [linyewei526/RelayLoop](https://github.com/linyewei526/RelayLoop) (Inference efficiency)
- **2026-12-31** · [sunshy-1/LoopedSpec-Bench](https://github.com/sunshy-1/LoopedSpec-Bench) (Inference efficiency)
- **2026-12-31** · [demartinogiuseppe/loopwise](https://github.com/demartinogiuseppe/loopwise) (Training stability)

## Contents

- [🔁 Architectures](#-architectures) (20)
  - [Mixture-of-loops and routing](#mixture-of-loops-and-routing) (7)
  - [Dynamic depth and halting](#dynamic-depth-and-halting) (13)
- [🖼️ Beyond Language](#-beyond-language) (29)
  - [Looped diffusion transformers](#looped-diffusion-transformers) (6)
  - [Vision and geometry](#vision-and-geometry) (14)
  - [World models](#world-models) (1)
  - [Robotics and policies](#robotics-and-policies) (2)
  - [Games and planning](#games-and-planning) (4)
  - [Molecules and science](#molecules-and-science) (1)
  - [Forecasting and time series](#forecasting-and-time-series) (1)
- [📐 Theory & Reasoning](#-theory--reasoning) (42)
  - [Expressivity results](#expressivity-results) (10)
  - [Latent reasoning](#latent-reasoning) (29)
  - [Interpretability and analysis](#interpretability-and-analysis) (3)
- [⚙️ Efficiency & Training](#-efficiency--training) (91)
  - [Training stability](#training-stability) (38)
  - [Inference efficiency](#inference-efficiency) (53)
- [🧪 Surveys and Reading Lists](#-surveys-and-reading-lists) (3)
- [📚 Foundations and Related Fields](#-foundations-and-related-fields) (6)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🔁 Architectures

*Loop mechanisms and routing.*

<a id="mixture-of-loops-and-routing"></a>

<details>
<summary><b>Mixture-of-loops and routing (7)</b></summary>

- **[HelixLoop: Scaling Looped Transformers with Loop Transition Blocks](https://arxiv.org/abs/2612.24497)**  
  Not stated · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24497)]  
  HelixLoop separates unshared prelude and coda layers around an intact standard-attention core with a lightweight Loop Transition Block at each pass exit. It targets diminishing returns after a few passes and abrupt readout shifts at shared exits, alongside Attention Residuals.

- **[Graph-Looped Transformer](https://arxiv.org/abs/2612.23876)**  
  Not stated · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23876)]  
  Proposes Graph-Looped Transformers for the data-constrained, compute-abundant regime. Instead of stacking decoder blocks in a line, it arranges them in a complete graph, building on improved residual connections and looping.

- **[alfredplpl/looped-moe-guide](https://github.com/alfredplpl/looped-moe-guide)**  
  alfredplpl · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Code](https://github.com/alfredplpl/looped-moe-guide)] [[Project](https://huggingface.co/spaces/alfredplpl/meguru-cpu-demo)] [[Model](https://huggingface.co/alfredplpl/meguru-cpu-1p54b-magpie)] ![GitHub stars](https://img.shields.io/github/stars/alfredplpl/looped-moe-guide?style=social)  
  Japanese guide with a CPU walkthrough of a looped MoE: 8 independent layers with the middle 4 run twice, 42 experts per layer with top-2 routing. The released Meguru CPU model has 1,536,606,720 stored parameters and was trained on about 10B tokens.

- **[What Survives a Loop? A Shared Decision Model for Encoders and Decoders](https://arxiv.org/abs/2611.40948)**  
  Yixin Peng, Stefan Decker · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40948)]  
  Looped Attention Residuals lets each sublayer weight earlier outputs from the current pass and read a tokenwise sum from each completed pass. Eight variants are pretrained on 3B FineWeb-Edu tokens and tested on CommonsenseQA. With four passes and direct fine-tuning, depth reads raise held-out accuracy by 10.23 points for the encoder and 0.96 for the decoder.

- **[MoTA: Moment-Tilted Attention for Looped Transformers](https://arxiv.org/abs/2611.39477)**  
  Long Qian, Bingke Zhu, Yu Li, Xiaomian Kang, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39477)]  
  Introduces Moment-Tilted Attention, where the attention weights both retrieve content and write a compact target for the next loop. Soft moment matching sets a closed-form step size, with a descent guarantee for the dual objective. Reports consistent pretraining gains over standard looped Transformers across four model sizes.

- **[Mixture-of-Loops Transformer](https://arxiv.org/abs/2611.34923)**  
  Lianghui Zhu, Shijie Wang, Xinggang Wang, Jinze Bai, et al. · *Preprint* · 2026-11-25 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.34923)] [[Code](https://github.com/hustvl/MoLT)] ![GitHub stars](https://img.shields.io/github/stars/hustvl/MoLT?style=social)  
  Mixture-of-Loops Attention uses KV as memory for selective reuse across loops, with MoLT-R, MoLT-KV and U-shaped MoLT variants. In 400B-token pretraining U-MoLT achieves 1.7x validation cross-entropy token efficiency over OLMo3 at 700M, and matches non-looped OLMo3 latency at 996.6 vs 1,000.6 ms on S-size models.

- **[Looping Beyond Twice: A Scalable Recipe for Looped Mixture-of-Experts](https://arxiv.org/abs/2610.01153)**  
  Di He, Pengxiang Li, Da Chang, Qingyan Meng, et al. · *Preprint* · 2026-10-01 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.01153)] [[Code](https://github.com/hed-ucas/LOOM)] ![GitHub stars](https://img.shields.io/github/stars/hed-ucas/LOOM?style=social)  
  LOOM scales residual updates, re-injects the input embedding each loop, and uses per-loop routers and a Looping Residual. The 1.7B model trained on 60B tokens peaks at 9 loops, reducing perplexity from 9.62 to 7.77 and raising average zero-shot accuracy from 42.4% to 47.7%.

</details>

<a id="dynamic-depth-and-halting"></a>

<details>
<summary><b>Dynamic depth and halting (13)</b></summary>

- **[lianglongwu01/zero-fixpoint-banach](https://github.com/lianglongwu01/zero-fixpoint-banach)**  
  lianglongwu01 · *GitHub* · 2026-12-31 · `💻 code / results`  
  [[Code](https://github.com/lianglongwu01/zero-fixpoint-banach)] ![GitHub stars](https://img.shields.io/github/stars/lianglongwu01/zero-fixpoint-banach?style=social)  
  Router-free dynamic computation depth for Looped Transformers using spectral contraction, bias=False and row-stochastic attention, with stopping on arrival and convergence. On 64-node pointer chasing over 3 seeds, it reports 100.0% accuracy at 2x+ the training depth and 2.55x fewer steps on easy queries, against a fixed-14-step baseline.

- **[Looping in Context: Node Classification with Looped Prior-Fitted Networks](https://arxiv.org/abs/2612.45524)**  
  Jeongwhan Choi, Jonghyeok Shin, Jongwoo Kim, Woosung Kang, et al. · *ICLR 2027* · 2026-12-28 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2612.45524)]  
  Analyzes depth in the 12-layer NodePFN across 23 benchmarks, then proposes Looped NodePFN: one block applied repeatedly, with depth chosen per graph from held-out labeled nodes. With one-tenth of the parameters it reaches a 64.0% mean score versus 64.6% for the 12-layer model, and predicts up to 5.1 times faster.

- **[How Weight Quantization Changes Adaptive Computation in Looped Language Models](https://github.com/GambiTechnologies/looped-transformers-halting-rule-quantization)**  
  GambiTechnologies · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/GambiTechnologies/looped-transformers-halting-rule-quantization)] ![GitHub stars](https://img.shields.io/github/stars/GambiTechnologies/looped-transformers-halting-rule-quantization?style=social)  
  Cache-free Ouro-1.4B experiments on whether halting rules survive weight quantization. On 3,000 held-out science questions, recalibrating thresholds gave 2,453 correct versus 2,451 with the original thresholds at similar latency. The original model stopped at two loops on 1,162 questions and the quantized model on 27. Preprint, not peer reviewed.

- **[ASH: Activation Snapshot Halting](https://github.com/itsflownium/ash)**  
  itsflownium · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/itsflownium/ash)] ![GitHub stars](https://img.shields.io/github/stars/itsflownium/ash?style=social)  
  Training-free per-token adaptive depth for looped transformers, with thresholds set by one-time calibration. It supports Inkling 2, Ouro and Huginn and checks equivalence against each model's own forward pass. Fixed-depth decode is 2.7–7.4x faster than the models' own generate() on an RTX PRO 6000.

- **[Gated Loops](https://github.com/123123213weqw/gated-loops)**  
  123123213weqw · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/123123213weqw/gated-loops)] ![GitHub stars](https://img.shields.io/github/stars/123123213weqw/gated-loops?style=social)  
  Small-scale study of looped transformers with learned depth gates. On pointer chasing, a looped 4-layer stack solves h hops when loops ≥ h, matching unlooped stacks with more parameters. Fine-tuning pretrained LMs with a looped middle block at matched FLOPs is 0.036 ± 0.002 nats worse on SmolLM2-1.7B.

- **[lmartinezai/rltforencoder](https://loganmartinez.dev/papers/gated-state-merge-looped-encoders)**  
  lmartinezai · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Paper](https://loganmartinez.dev/papers/gated-state-merge-looped-encoders)] [[Code](https://github.com/lmartinezai/rltforencoder)] ![GitHub stars](https://img.shields.io/github/stars/lmartinezai/rltforencoder?style=social)  
  Adapts the Recurrent Looped Transformer gated merge from the token axis to the depth axis for bidirectional encoders. Uses ModernBERT-large layers (prelude, core applied R times, coda), distilled from ModernBERT-large. Includes a paper, a halting evaluation, run records and reproduction scripts for 18 trained models.

- **[SwiftLoop: Selective Refinement for Adaptive Implicit Reasoning in Looped Transformers](https://arxiv.org/abs/2611.31481)**  
  Tianyi Zhao, Ke Wan, Chen Chen · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31481)]  
  Inference-time framework for selective recurrent refinement via position-wise freezing, with lightweight policies learned from hindsight supervision based on K/V reusability and functional impact. Reports better accuracy-computation trade-offs than fixed-loop inference and adaptive baselines, with measured acceleration; also applied to recurrent prompt prefilling.

- **[ElTab: Elastically Looped Tabular Transformers](https://arxiv.org/abs/2610.41819)**  
  Mieszko Komisarczyk, Saurabh Mathur, Maurice Kraus, Sriraam Natarajan, et al. · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.41819)]  
  A single model trained across computational budgets by supervising randomly sampled early exits. On 30 OpenML classification datasets it matches six depth-specific looped models while cutting training cost by more than half, and matches a 12-layer TabPFN-style baseline with 25% fewer inference FLOPs.

- **[Accordion: Elastic-Depth Inference via Fixed-Prefix Layer Looping](https://arxiv.org/abs/2610.32492)**  
  Yudong Zhang, Wei Ding, Kaili Zheng, Yuchen Ding, et al. · *Preprint* · 2026-10-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.32492)]  
  MoE model supporting five inference budgets via fixed-prefix layer looping, pretrained on 3.6T tokens. Increasing depth improves Accordion-6B-A0.5B's five-category macro-average across 37 tasks by 3.01 percentage points, with the middle budget capturing 89% of the gain using half the additional layer executions.

- **[Scaling RNA Foundation Models through Iterative Refinement](https://arxiv.org/abs/2610.13106)**  
  Pengan Chen, Liang Hong, Xinyuan Liu, Han Huang, et al. · *Preprint* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.13106)]  
  Eco-RNA is an 80M-parameter RNA foundation model whose shared Transformer core is applied repeatedly, with iteration count chosen after training. On RNAGym, one to four iterations raises aggregate absolute Spearman from 0.242 to 0.286; at four iterations it surpasses Evo 2 40B on all three aggregate fitness metrics.

- **[LLMBaize/baize](https://github.com/LLMBaize/baize)**  
  LLMBaize · *GitHub* · 2026-09-15 · `💻 code / results`  
  [[Code](https://github.com/LLMBaize/baize)] ![GitHub stars](https://img.shields.io/github/stars/LLMBaize/baize?style=social)  
  Minimal Recurrent-Depth Transformer language model with prelude, looped recurrent block and coda, LTI-stable injection, loop-index embeddings, depth LoRA and ACT early stopping. Covers tokenizer, pretraining, SFT, DPO, inference and benchmarks on a single GPU.

- **[nilskiKonjIzDunava/fprm](https://arxiv.org/abs/2606.18206)**  
  nilskiKonjIzDunava · *GitHub* · 2026-06-11 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2606.18206)] [[Code](https://github.com/nilskiKonjIzDunava/fprm)] ![GitHub stars](https://img.shields.io/github/stars/nilskiKonjIzDunava/fprm?style=social)  
  Official implementation of Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers. Includes dataset builders for Sudoku-Extreme, Maze-Hard and state tracking, Hydra training configs, and TRM, HRM and Transformer baselines.

- **[RavenXAILabs/OpenMythos-MLX](https://github.com/RavenXAILabs/OpenMythos-MLX)**  
  RavenXAILabs · *GitHub* · 2026-06-02 · `💻 code / results`  
  [[Code](https://github.com/RavenXAILabs/OpenMythos-MLX)] ![GitHub stars](https://img.shields.io/github/stars/RavenXAILabs/OpenMythos-MLX?style=social)  
  Pure MLX port of OpenMythos, a Recurrent-Depth Transformer with MoE, MLA and ACT halting, plus a mixture-of-depths attention variant. Reports training at 2 loops with lowest loss at 8 loops on security-domain data on an M4 Max.

</details>

## 🖼️ Beyond Language

*Looping in vision, diffusion and embodied models.*

<a id="looped-diffusion-transformers"></a>

<details>
<summary><b>Looped diffusion transformers (6)</b></summary>

- **[Don't Restart the Loop: Carrying State in Looped Diffusion Language Models](https://arxiv.org/abs/2612.24815)**  
  Not stated · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24815)] [[Code](https://github.com/sdi1100041/carry-looped-diffusion)] ![GitHub stars](https://img.shields.io/github/stars/sdi1100041/carry-looped-diffusion?style=social)  
  Looped diffusion language models iterate over denoising steps and over loop iterations within each step. In the standard form only the partially unmasked sequence passes between denoising steps. The paper carries state, including hidden states and predictions at masked positions, across steps.

- **[LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation](https://arxiv.org/abs/2612.09152)**  
  *Preprint* · 2026-12-10 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.09152)] [[Code](https://github.com/YeyingLab/LoopHR)] ![GitHub stars](https://img.shields.io/github/stars/YeyingLab/LoopHR?style=social)  
  Training-free high-resolution text-to-image generation that allocates loop depth by image content instead of giving a clear sky and dense texture the same network depth. Targets layout inconsistency of window fusion and the quadratic attention of full-canvas inference.

- **[Mixture of Looped Modalities](https://arxiv.org/abs/2611.41582)**  
  Pedro M. P. Curvo, Mohammad Mahdi Derakhshani, Gertjan J. Burghouts, Jan-Willem van de Meent, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41582)]  
  MoLo reuses each modality's core weights on its own depth grid, with joint attention across modalities. One 188M-parameter model is trained for text-to-image and image-to-text generation with continuous flows. On five prompt-following benchmarks its average is higher than 13 of 15 published text-to-image generators, using under 3% of the parameters of the four above 6B.

- **[Distill to Loop: Turning Pretrained Diffusion Transformers into Looped Models with Adjustable Depth](https://arxiv.org/abs/2611.31977)**  
  Virginia Tech · *Preprint* · 2026-11-24 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.31977)] [[Code](https://github.com/WinterCCC/Distill-to-Loop)] ![GitHub stars](https://img.shields.io/github/stars/WinterCCC/Distill-to-Loop?style=social)  
  Distills a pretrained non-looped diffusion transformer into a looped student initialized from teacher blocks, treating each loop as an ODE step in depth, and adds loop guidance. On SD3-medium, a student with about 37% of the teacher's parameters matches the teacher on average over four metrics with two to four loops.

- **[LoopFit: Retrofitting Pretrained Diffusion Transformers with Recurrent Refinement](https://arxiv.org/abs/2611.32175)**  
  Xiaocheng Lu, Haoxi Li, Dazhao Du, Tao Han, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32175)]  
  Retrofits pretrained diffusion transformers with recurrent blocks using Residual Attention Modulation, a Residual Relay Loss and a noise-dependent depth schedule. Across 12 visual puzzle settings LoopFit solves 89.8% of boards, versus 87.8% for the strongest baseline evaluated on all 12.

- **[RLS-ResearchLab/sc-elt](https://github.com/RLS-ResearchLab/sc-elt)**  
  Research Labs Sup'Com (RLS) · *GitHub* · 2026-08-11 · `💻 code / results`  
  [[Code](https://github.com/RLS-ResearchLab/sc-elt)] ![GitHub stars](https://img.shields.io/github/stars/RLS-ResearchLab/sc-elt?style=social)  
  From-scratch PyTorch two-stage latent diffusion pipeline (ViT-VAE then looped DiT) implementing Elastic Looped Transformers with inter-loop self-distillation, compared against DiT-B and non-distilled Looped-DiT-B on Oxford Flowers-102. Independent reimplementation of arXiv:2604.09168.

</details>

<a id="vision-and-geometry"></a>

<details>
<summary><b>Vision and geometry (14)</b></summary>

- **[LoopViM: Looped Visual Memory Transformer](https://arxiv.org/abs/2612.11715)**  
  *Preprint* · 2026-12-13 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.11715)] [[Code](https://github.com/Inception3D/LoopViM)] ![GitHub stars](https://img.shields.io/github/stars/Inception3D/LoopViM?style=social)  
  Looped visual memory transformer for recurrent visual reasoning. A compact working memory initialized from sampled input features persists across iterations and is updated jointly with dense features. At each iteration it gathers evidence from the dense context and redistributes it, avoiding full attention cost linear in recurrent depth.

- **[BiLoopFormer: Reusing a Shared Transformer Stack Forward and Backward for Vision](https://arxiv.org/abs/2612.03102)**  
  Zhuoran Zheng · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.03102)]  
  Runs a shared transformer stack forward under a prefix mask and backward, in reverse block order, under a suffix mask, then joins the two pooled states in a bi-LSTM read-out. At matched FLOPs it has 3.6× fewer parameters than a ViT on CIFAR-10. It comes within 0.5 dB of a UNet on synthetic underwater restoration.

- **[IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction](https://arxiv.org/abs/2611.41178)**  
  Guanfeng Tang, Renkai Luo, Cheng Dai, Siming Li, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41178)]  
  Feed-forward 4D driving scene reconstruction that unifies instance segmentation, tracking, Gaussian reconstruction and motion estimation. A shared-weight Looped Transformer iteratively refines multi-frame geometric features for camera pose and depth. On Waymo it reports a 2.57% PSNR gain over the state-of-the-art pose-free baseline, with 6.4% of its parameters and a 3.45x speedup.

- **[Intellindust-AI-Lab/LoopDVR](https://github.com/Intellindust-AI-Lab/LoopDVR)**  
  Intellindust AI Lab · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/Intellindust-AI-Lab/LoopDVR)] ![GitHub stars](https://img.shields.io/github/stars/Intellindust-AI-Lab/LoopDVR?style=social)  
  Code and pretrained weights for Looped Transformer for Efficient Dense Visual Recognition (LoopDet detection, plus segmentation and pose models), with COCO val2017 results and a browser demo.

- **[When Does Reusing Layers Help Multimodal Embeddings?](https://arxiv.org/abs/2611.19827)**  
  Zhizhang Hu, Yue Zhang · *Preprint* · 2026-11-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.19827)]  
  Studies eleven loop designs on three checkpoints of one vision-language architecture. On MMEB-V2, a standard added loop loses 0.46 points against its trained control; an intermediate generative stage changes this to +0.36, and a model pretrained with recurrence gains +4.23 over its loop-removed control.

- **[One Block Is Enough: LoopMR for Accelerated MRI Reconstruction](https://arxiv.org/abs/2611.14947)**  
  Cedars-Sinai Medical Center · *Preprint* · 2026-11-11 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.14947)] [[Code](https://github.com/hym97/LoopMR)] ![GitHub stars](https://img.shields.io/github/stars/hym97/LoopMR?style=social)  
  Reuses a single Restormer block at every iteration of an unrolled MRI reconstruction network. On four datasets it outperforms E2E-VarNet, PromptMR and PromptMR+ in PSNR and SSIM at every acceleration factor, with 10.3M parameters versus 92.9M for PromptMR+.

- **[filliptm/solv3r-demo](https://github.com/filliptm/solv3r-demo)**  
  filliptm · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/filliptm/solv3r-demo)] ![GitHub stars](https://img.shields.io/github/stars/filliptm/solv3r-demo?style=social)  
  Web app running the released Solv3R model on GPU, showing cameras and point cloud converging after each solver call, with offline, incremental and streaming modes, a solver lab, and Gaussian splat training from solves.

- **[Solv3R: 3D Looped Transformer as a Multi-view Solver](https://arxiv.org/abs/2611.02857)**  
  Jeong-gi Kwak, Andrea Tagliasacchi, Sho Kagami, Yuki Ono, et al. · *Preprint* · 2026-11-02 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.02857)] [[Code](https://github.com/ubc-vision/solv3r)] ![GitHub stars](https://img.shields.io/github/stars/ubc-vision/solv3r?style=social)  
  A looped transformer that continues solving multi-view geometry from its current state with an iteration-count-independent update operator. One learned solver supports offline and incremental reconstruction, relocalization and streaming, with solved-view representations cached as KV context.

- **[Loop to Look Better: Learning Adaptive Depth for Question-Guided Perception in Vision-Language Models](https://arxiv.org/abs/2610.30824)**  
  Wencheng Ye, Anning Hu, Hongye Fang, Tianyi Wang, et al. · *Preprint* · 2026-10-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.30824)]  
  LoopLook recurrently revisits a middle-to-late window of the vision encoder with question injection, a learned stopping mechanism and token-wise Mixture-of-Looks. Across four backbones and eight benchmarks it yields gains of up to 8.6% on MMStar and 8.1% on HallusionBench.

- **[HistoLoop: Coarse-to-Fine Spatial Context Integration with a Looped Transformer for Histology-Based Spatial Gene Expression Prediction](https://arxiv.org/abs/2610.28339)**  
  Ziang Liu, Jie Liu, Shuai Li, Yigui Feng, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.28339)]  
  Looped Transformer applying shared modules across recurrent steps at increasingly fine resolutions. On HEST-1k, a single model trained jointly on six cancer types achieves a macro-averaged HVG50 Pearson correlation of 0.480, versus 0.435 for the strongest baseline.

- **[One Block, Multiple Depths: Recurrent Vision Transformers with Depth-Programmed Experts](https://arxiv.org/abs/2610.12448)**  
  Adrian Bulat, Yassine Ouali, Georgios Tzimiropoulos · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12448)]  
  A single Transformer block applied recurrently, with the FFN at each depth a convex combination of a shared expert bank programmed by a normalized depth coordinate. Trained from scratch, reViT-B/16 attains DeiT III accuracy with about 70% fewer stored parameters; elastic-depth training lets one checkpoint run at multiple depths.

- **[LoopMoEVR: Loop-Based Degradation-Aware Mixture-of-Experts for Unified UHD Video Restoration](https://arxiv.org/abs/2610.05109)**  
  Yucheng Xin, Runci Bai, Yongcong Wang, Guangwei Gao, et al. · *Preprint* · 2026-10-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.05109)]  
  Loop-based mixture-of-experts with degradation-conditioned low-rank loop embeddings and an input-conditioned depth predictor setting loop iterations. With about 0.884M trainable parameters it handles UHD video dehazing, deraining, denoising and low-light enhancement.

- **[LoopVAE: Recurrent Depth Across Scales for Visual Tokenization](https://arxiv.org/abs/2609.11516)**  
  Zhiying Lu · *Preprint* · 2026-09-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.11516)]  
  LoopVAE reuses a scale- and loop-conditioned core within and across scales while keeping resolution-changing transitions independent. On ImageNet-256 the 29M-parameter convolutional model reaches 0.28 rFID and 32.54 dB PSNR, using approximately 65% fewer parameters than 84M reference VAEs.

- **[nv-tlabs/dvlt](https://github.com/nv-tlabs/dvlt)**  
  NVIDIA · *GitHub* · 2026-05-30 · `💻 code / results`  
  [[Code](https://github.com/nv-tlabs/dvlt)] ![GitHub stars](https://img.shields.io/github/stars/nv-tlabs/dvlt?style=social)  
  Official implementation of Déjà View, a recurrent transformer for multi-view 3D reconstruction that loops a shared frame/global attention block with discrete depth indexing, so refinement steps K become an inference-time compute knob. Includes model weights, evaluation and training code.

</details>

<a id="world-models"></a>

<details>
<summary><b>World models (1)</b></summary>

- **[Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling](https://arxiv.org/abs/2611.36219)**  
  Jingpeng Yang, Yikun Wang, Panjun Liu, Xinyao Zhuang, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36219)]  
  A world action model built on a looped Transformer that shares block parameters across recurrent iterations, with deep supervision and an adaptive mechanism varying recurrent depth at inference to reduce robot execution steps. Evaluated on LIBERO-Plus, RoboTwin 2.0 and real-world manipulation.

</details>

<a id="robotics-and-policies"></a>

<details>
<summary><b>Robotics and policies (2)</b></summary>

- **[LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers](https://github.com/AFARI-Research/LoopDrive)**  
  Afari Intelligent Drive · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/AFARI-Research/LoopDrive)] [[Project](https://victorvv-1024.github.io/LoopDrive/)] ![GitHub stars](https://img.shields.io/github/stars/AFARI-Research/LoopDrive?style=social)  
  Camera-based end-to-end driving planner built on DrivoR. The perception encoder and trajectory decoder are looped with shared blocks. The looped encoder is distilled from DINOv2 on ImageNet, then adapted to NAVSIM driving with LoRA. Reports 48% fewer parameters and 16.5% less compute than DrivoR. Checkpoints are not yet released.

- **[VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies](https://arxiv.org/abs/2611.39287)**  
  A Adith · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39287)]  
  Flow-matching manipulation policy whose observation encoder is a looped Transformer built on MoLT, trained with an action loss after every loop. On 1,116 teleoperated demonstrations it reaches 3.24° arm error on 56 held-out episodes, on par with ACT (3.22°). A parameter-matched non-looped ablation overfits.

</details>

<a id="games-and-planning"></a>

<details>
<summary><b>Games and planning (4)</b></summary>

- **[GameLoop: Recurrent Decision Model for Real-Time Visual Game Control](https://arxiv.org/abs/2612.44595)**  
  Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, et al. · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44595)]  
  1B recurrent VLA controller using a weight-shared Loop Transformer with a non-autoregressive pointer readout. High-confidence Loop-1 actions lock and guide Loop-2 refinement. On 20 GameDojo games it reaches 41.7% Easy real-time win rate at 141.9 ms per step, and 31.0% vs 16.0% task completion on GameLoop-Bench in GTA V.

- **[centillex-labs/looped-tetris](https://github.com/centillex-labs/looped-tetris)**  
  centillex-labs · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Code](https://github.com/centillex-labs/looped-tetris)] ![GitHub stars](https://img.shields.io/github/stars/centillex-labs/looped-tetris?style=social)  
  A ~500K-parameter looped transformer (1 prelude block, 2 shared core blocks looped K times, 1 coda block) trained to play 10×20 Tetris. A low-rank inter-loop gate lets it run more loops at test time than in training. Tools compare loop counts on matched 7-bag sequences by lines cleared, survival, regret and latency. The README reports no results.

- **[Tempo: a chess engine with no search](https://github.com/i1288/tempo)**  
  i1288 · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/i1288/tempo)] ![GitHub stars](https://img.shields.io/github/stars/i1288/tempo?style=social)  
  A 12.5M-parameter looped transformer that refines one internal state per tick and reads its move from it, with no tree search. Trained on 62M Lichess positions with Stockfish labels, it reaches 2228 ± 46 Elo vs Stockfish 19 (UCI_Elo, 8 ticks per move).

- **[Looped transformers on mazes: train small, solve big by thinking longer](https://moerlemans.github.io/2026/12/04/looped-transformer-mazes.html)**  
  moerlemans · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Post](https://moerlemans.github.io/2026/12/04/looped-transformer-mazes.html)] [[Code](https://github.com/moerlemans/looped-transformers-maze)] ![GitHub stars](https://img.shields.io/github/stars/moerlemans/looped-transformers-maze?style=social)  
  A 0.88M-parameter looped transformer (prelude, 2 shared core blocks, coda) trained on 5×5 to 12×12 mazes with 30 passes, using truncated backprop, a progressive loss and clipped 2D RoPE. Looping longer at test time solves larger mazes: 25×25 rises from 2% at 30 passes to 89.5% at 1500 passes; 33×33 reaches 61.5%.

</details>

<a id="molecules-and-science"></a>

<details>
<summary><b>Molecules and science (1)</b></summary>

- **[LoopChem: Addressing Representation Alignment and Derivation-State Decay across Loops in Molecular String Generation](https://arxiv.org/abs/2612.14519)**  
  *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14519)]  
  Parameter-efficient looped transformer for de novo SMILES generation, evaluated on QM9, ZINC250k, ChEMBL and COCONUT. Combines continuous step-positional injection, layer-normalization re-centering and an auxiliary objective against alignment drift and derivation-state decay across loops.

</details>

<a id="forecasting-and-time-series"></a>

<details>
<summary><b>Forecasting and time series (1)</b></summary>

- **[Where Does More Computation Help? Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers](https://arxiv.org/abs/2612.23966)**  
  Not stated · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23966)]  
  Develops two looped Transformer architectures for geospatial forecasting, Mid-Loop and Tail-Loop, which repeatedly execute the middle and final spatial blocks. Asks whether different locations benefit from different amounts of computation, and evaluates training from scratch.

</details>

## 📐 Theory & Reasoning

*Expressivity and algorithmic reasoning.*

<a id="expressivity-results"></a>

<details>
<summary><b>Expressivity results (10)</b></summary>

- **[Weight-Space Programming as Compilation](https://arxiv.org/abs/2612.46094)**  
  Technical University of Munich · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46094)] [[Post](https://ahmedehabb.github.io/blog/2026/weight-space-programming-as-compilation/)] [[Code](https://github.com/ahmedehabb/wsp-compiler)] ![GitHub stars](https://img.shields.io/github/stars/ahmedehabb/wsp-compiler?style=social)  
  Introduces wsp-compiler, a deterministic framework that lowers Python logic to PyTorch weights without gradient descent. It reaches a 0.962 mean score on eight WeightBench tasks. It also compiles formally verified looped Transformers, including exact A* search, plain Python programs and a 3-layer RISC CPU.

- **[tfwe/loopgate](https://github.com/tfwe/loopgate)**  
  tfwe · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/tfwe/loopgate)] [[Project](https://carloflores.com/loopgate/)] ![GitHub stars](https://img.shields.io/github/stars/tfwe/loopgate?style=social)  
  Compiles an externally clocked digital computer into 146 nonzero weights of a frozen looped transformer that runs circuits of up to 128 gates. A single Triton launch runs 4,096 distinct netlists in 3.38 ms (N=64). PyTorch FP16/BF16 runs are 100% bit-exact across 224 test cases. Includes a WebGPU demo.

- **[Depth Is Not Enough: Compositional Generalization in Looped Transformers](https://arxiv.org/abs/2612.12889)**  
  *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12889)]  
  Studies which tasks looped transformers generalize to compositionally. Introduces a task ladder from prefix scans to serialized arithmetic trees that increases the difficulty of syntax inference (locating operands) and syntax execution (computing with them) for DAG-structured computations.

- **[Expressivity Gains and Frozen-KV Bottlenecks in Looped Transformers](https://arxiv.org/abs/2612.12433)**  
  *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12433)]  
  Compares standard looped transformers with frozen-KV looped transformers, which cache keys and values once. Shows their expressivity boundary depends on parallel cross-loop context updates. Standard looping matches any unshared transformer of the same depth.

- **[A looped transformer that computes SHA-256](https://github.com/fischerf/looped-sha256-transformer)**  
  Florian Fischer · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/fischerf/looped-sha256-transformer)] ![GitHub stars](https://img.shields.io/github/stars/fischerf/looped-sha256-transformer?style=social)  
  One 4-layer transformer block with weights set by formula, not training, applied once per SHA-256 compression round, computes digests bit-exactly. All 1,976 tested message lengths (0–1,975 bytes) were correct in float64. A streaming variant was tested up to 100,000 bytes. It supports a working paper on how much numerical precision exact transformer programs need.

- **[What Makes Recurrence Generalize Across Lengths?](https://arxiv.org/abs/2611.29171)**  
  Yoonsung Jung, Sunghun Jung, Louise Nayeong Koh, Yongjun Choi · *NeurIPS 2026 AXIOM Workshop* · 2026-11-22 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.29171)]  
  Controlled state-tracking study varying operation representation, positional encoding and recurrent capacity. Scaling the recurrent operator reaches 35.1% exact match on sequences of 20-40 operations after training on 2-10, while substantially larger fixed-depth Transformers remain at 0%.

- **[Internalizing Chain-of-thought into Looped Transformers](https://arxiv.org/abs/2610.25998)**  
  Kehang Zhou, Pinyan Lu · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25998)]  
  Constructs constant-bit-size looped transformers interpolating between chain-of-thought and latent thought. For loop count L, simulates a time-t(n), space-s(n) Turing machine with context window O(s(n)/L) and O(t(n)s(n)^(1/k)/L) generated tokens, reducing both by a factor L; also holds with softmax attention.

- **[Learning to Extrapolate in Depth with Looped Transformers](https://arxiv.org/abs/2610.14456)**  
  Huitao Yang, Jianhao Huang, Zixuan Wang, Baharan Mirzasoleiman · *Preprint* · 2026-10-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.14456)]  
  For all-pairs graph connectivity, shows population training at depth K converges to an update governed by one effective parameter, creating a finite extrapolation window with explicit endpoints. Bounds the graph hardness solvable beyond training, with certified depth gain growing exponentially as training depth outpaces training hardness.

- **[Recurrent Looped Transformer](https://arxiv.org/abs/2610.07591)**  
  Yifan Zhang, Jichen Feng, Shihan Qin, Sun-Yuan Kung, et al. · *Preprint* · 2026-10-06 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.07591)] [[Code](https://github.com/yifanzhang-pro/recurrent-looped-tranformer)] ![GitHub stars](https://img.shields.io/github/stars/yifanzhang-pro/recurrent-looped-tranformer?style=social)  
  RLT splits layers between a parallel causal encoder and a recurrent decoder merging the previous token's final state. Trained on at most 40 bits, two splits generalize parity to 256 bits at 100% in every seed while the Transformer stays at chance; swap-based S5 at 8x length reaches 97% versus under 1%.

- **[lucidrains/RLT](https://github.com/lucidrains/RLT)**  
  lucidrains · *GitHub* · 2026-09-13 · `💻 code / results`  
  [[Code](https://github.com/lucidrains/RLT)] ![GitHub stars](https://img.shields.io/github/stars/lucidrains/RLT?style=social)  
  Unofficial PyTorch implementation of the Recurrent Looped Transformer, with optional truncated BPTT, next-latent prediction loss, variable recurrent block lengths and an enwik8 training script. MIT licensed.

</details>

<a id="latent-reasoning"></a>

<details>
<summary><b>Latent reasoning (29)</b></summary>

- **[Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer](https://arxiv.org/abs/2612.51096)**  
  Shivesh Rane · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.51096)]  
  Controlled GRPO on a 26.4B MoE variable-loop model with 12 looped core layers, using d-hop pointer chasing. Squeezed L=3 uses 30-37% fewer tokens than squeezed L=1 (93.9 vs 148.5 at d=12). Per-loop linear probes find no latent multi-hop composition; the extra loops compress scaffolding.

- **[Beyond Training Depth in Small Looped Transformers: When Gating Helps and When Solutions Drift](https://arxiv.org/abs/2612.49438)**  
  Luyuan Li · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49438)]  
  Studies weight-tied looped Transformers on Sudoku, spanning-tree mazes and 3-SAT, separating fixed-round accuracy, post-solve retention and verifier-halted solve rates. At width 96, a gated model exceeded an anchored baseline by 7.8-39.8 percentage points at round 64. Selecting on validation accuracy narrowed the gap.

- **[From Weight Sharing to Circuit Reuse: Enabling Silent Serial Computation in Looped Transformers](https://github.com/smart-pigsy/circuit-reuse-looped-lm)**  
  Shanghai Artificial Intelligence Laboratory · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/smart-pigsy/circuit-reuse-looped-lm)] ![GitHub stars](https://img.shields.io/github/stars/smart-pigsy/circuit-reuse-looped-lm?style=social)  
  Code and results for a study across 37 models and 143 operators of whether a Transformer can reuse an intermediate result within one forward pass. On frozen Nanbeige Base v2, a shared rank-16 Relay (196,608 parameters) raises four-pass ALAL accuracy from 10.0% to 80.8%.

- **[GaneshKar1/looped-transformer-vs-reg-transformer](https://github.com/GaneshKar1/looped-transformer-vs-reg-transformer)**  
  GaneshKar1 · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/GaneshKar1/looped-transformer-vs-reg-transformer)] ![GitHub stars](https://img.shields.io/github/stars/GaneshKar1/looped-transformer-vs-reg-transformer?style=social)  
  Tests whether a 4-layer transformer looped 3 times can use extra test-time loops on variable-chain tracing, with training on 1-8 hops and testing on 1-16. With 6 test loops, loop4x3 reaches 0.81 accuracy at 16 hops, against 0.13 for dense12. A random-loop, input-injection variant saturates earlier. Single seed.

- **[Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?](https://arxiv.org/abs/2612.45939)**  
  Xiaoyang Chen, Zefeng He, Xinyu Zhang, Yunkai Chai, et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45939)]  
  Compares weight-tied pretrained looped LLMs with untied counterparts across six open-weight models under an identical long-CoT SFT setup. With per-token computation matched, untied models beat shared ones in accuracy on all pairs and give shorter responses. Concludes gains and CoT shortening come from compute scaling, not parameter reuse.

- **[Lkumar209/looped-vs-coconut-depo](https://github.com/Lkumar209/looped-vs-coconut-depo)**  
  Lkumar209 · *GitHub* · 2026-12-28 · `💻 code / results`  
  [[Code](https://github.com/Lkumar209/looped-vs-coconut-depo)] ![GitHub stars](https://img.shields.io/github/stars/Lkumar209/looped-vs-coconut-depo?style=social)  
  CPU pilot comparing a looped transformer with a Coconut-style latent-reasoning model on a synthetic graph-walking task (width 64, about 203,000 parameters, 6,000 steps, 8-node graphs). Trained with 3 loops, 4-hop accuracy averaged 86% over five seeds, and 70%, 66% and 63% with 4, 5 and 6 loops. Includes linear probes and state-swap tests.

- **[The Watermelon Game: Can Looped Transformers Compose What They Learn Apart?](https://arxiv.org/abs/2612.43807)**  
  Jiaheng Chen · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43807)]  
  Studies whether independently fine-tuned looped Transformer specialists keep a shared hidden-state communication interface. Across four benchmarks they approach full-depth ensemble accuracy at roughly half the estimated inference FLOPs. A receiver can use a fact from the sender's context but not one from its weights.

- **[Thinking is Talking: Looped Transformers Natively Support Latent Communication](https://arxiv.org/abs/2612.16395)**  
  *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16395)]  
  Introduces Native Latent Communication, which repurposes the recurrent computation interface of looped transformers for direct state exchange between model instances without extra training, alignment or text generation, since a module's output can be consumed by another instance of the same module.

- **[When Do Two Hops Suffice?Learning Reusable Composition in Looped Transformers](https://arxiv.org/abs/2612.15632)**  
  *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15632)]  
  Weight-shared looped transformers trained with shallow (at most 2-hop) supervision collapse past the training horizon. Causal interventions trace this to a representation-interface failure: hidden representations drift across loops even when single-step states decode to the right tokens.

- **[Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction](https://arxiv.org/abs/2612.14915)**  
  *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14915)]  
  Proposes the Dynamic-Width Looped Block, which evolves K isolated parallel hypothesis slots under shared weights as a third axis of test-time compute. Slots are coordinated through a cross-slot attention workspace, and per-variable predictions are collapsed locally via Sparsemax.

- **[Unleashing the Intuition Potential of Looped Reasoning Models with Memory-Based Steering](https://arxiv.org/abs/2612.08401)**  
  *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.08401)]  
  Introduces the push, a training-free, label-free, memory-based steering method for looped reasoning models. It moves each attempt away from its recent answers to repair failed attempts. Motivated by escape theory of open dynamical systems, in a latent space of more than 10^4 dimensions.

- **[Lkumar209/looped-probes](https://github.com/Lkumar209/looped-probes)**  
  Lkumar209 · *GitHub* · 2026-12-07 · `💻 code / results`  
  [[Code](https://github.com/Lkumar209/looped-probes)] ![GitHub stars](https://img.shields.io/github/stars/Lkumar209/looped-probes?style=social)  
  Tests deception probes on Inkling 2 Mini, with Qwen3-8B as non-looped control. RepE-trained probes transferred to roleplaying at the 31st–74th percentile of a random-direction null on Inkling, versus 97th–100th on Qwen. The author states this is a model difference, not yet a looping effect.

- **[divagr18/hidden-reasoning-loops](https://github.com/divagr18/hidden-reasoning-loops)**  
  divagr18 · *GitHub* · 2026-12-07 · `💻 code / results`  
  [[Code](https://github.com/divagr18/hidden-reasoning-loops)] ![GitHub stars](https://img.shields.io/github/stars/divagr18/hidden-reasoning-loops?style=social)  
  Tests whether TML-d24-varloop-research, which loops its middle 12 layers, can reason without written steps on word-chain following. After answer-only training on ≤8 hops (5 seeds), 24-hop accuracy is 0.22 with 1 pass and 0.97 with 5 (chance 0.25). Examines implications for chain-of-thought monitoring.

- **[Persistent Cross-Session Memory in Looped Transformers: Offline Sleep Consolidation, Kanerva Sparsity, and Shortcut-Free Evaluation](https://github.com/vonronge/looped-memory-transformers)**  
  Frederick von Rönge · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/vonronge/looped-memory-transformers)] ![GitHub stars](https://img.shields.io/github/stars/vonronge/looped-memory-transformers?style=social)  
  Adds persistent cross-session memory to looped transformers, using multi-head top-2 Kanerva sparse memory, input-free offline sleep loops and a test suite that checks for shortcuts. With 2 sleep loops the sparse memory (192 KiB state) reaches 100.00% mean recall on 3/3 seeds, and it collapses at 8 loops (1.98%). Test-time readout looping raises cross-session 2-hop recall from 15.22% to 29.43%.

- **[zzbcola/Sisyloop](https://github.com/zzbcola/Sisyloop)**  
  zzbcola · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Code](https://github.com/zzbcola/Sisyloop)] ![GitHub stars](https://img.shields.io/github/stars/zzbcola/Sisyloop?style=social)  
  Controlled study on 63.9M-parameter MiniMind that runs the middle 4 layers twice with shared weights. It compares this to an unshared 93.42M variant at equal compute on synthetic state-tracking and two-hop tasks. The looped model was no better than the baseline on bottleneck tasks. Gains from extra parameters appeared only on problems like the training data. One seed, development set only.

- **[tigerisaac/platonic-wiretap](https://github.com/tigerisaac/platonic-wiretap)**  
  tigerisaac · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/tigerisaac/platonic-wiretap)] ![GitHub stars](https://img.shields.io/github/stars/tigerisaac/platonic-wiretap?style=social)  
  Reads the hidden states of the looped model Ouro using frozen Qwen3-1.7B-Base and SmolLM3-3B-Base readers. Each reader uses one closed-form Procrustes rotation fit on 1-hop facts. Recovers unspoken 2-hop answers from Ouro-1.4B's last loop in 76% of cases (0% null). Telling feigned from genuine uncertainty fails (AUROC 0.4–0.6).

- **[kobkrit/tiny-loop-transformer](https://github.com/kobkrit/tiny-loop-transformer)**  
  kobkrit · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/kobkrit/tiny-loop-transformer)] ![GitHub stars](https://img.shields.io/github/stars/kobkrit/tiny-loop-transformer?style=social)  
  Trains tiny looped transformers from scratch (197K–3.5M layer parameters) on pointer-chasing reasoning, memorization and TinyStories. Over 10 seeds, 1×8 averages 84.8% against 73.3% for 8×1 at the same compute. Looping does not add memory: 2×4 scores 56.6% against 63.5% for 2×1. Results vary widely across seeds.

- **[Looped reasoning: where the hidden step lives](https://github.com/Lohitha0607/looped-reasoning)**  
  Lohitha0607 · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/Lohitha0607/looped-reasoning)] ![GitHub stars](https://img.shields.io/github/stars/Lohitha0607/looped-reasoning?style=social)  
  Trains a toy looped model from scratch and probes Inkling 2 Mini via NDIF. On two-step puzzles, a linear probe reads the hidden middle step at the start name at layer 12, rising across loop runs from 36% to 41% to 46% (control 7-9%, chance 6%), on 590 puzzles.

- **[looped-latent-language-es](https://github.com/DavidFlorez/looped-latent-language-es)**  
  DavidFlorez · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/DavidFlorez/looped-latent-language-es)] ![GitHub stars](https://img.shields.io/github/stars/DavidFlorez/looped-latent-language-es?style=social)  
  Tests whether a variable-loop transformer decodes via English when translating from Spanish, over 1-5 loop passes. Logit-lens decoding is near 0% English in prelude and core, then 67.1%-67.8% English at coda layer 19 (es→fr), before 96.0%-96.7% final accuracy. A row-norm rescaled lm_head control is included.

- **[When do stored facts become available in looped transformers?](https://arxiv.org/abs/2611.28808)**  
  Fabio Valerio Massoli, Arnau Padrés Masdemont, Jordi Ros Giralt, Arash Behboodi · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28808)]  
  Measures depth-resolved readable information in bits on synthetic factual recall and multi-hop reasoning using native readouts and tuned lenses. Supervision with depth-specific readouts at every loop makes near-final information readable after the first loop; patching in a released six-recurrence model redirects downstream bridge entities and the final answer.

- **[Specialized Large Language Models for Markovian Reasoning: Structural Cache Compression, Transition Pretraining, and Dual-Loop Transformers](https://arxiv.org/abs/2611.28285)**  
  Haibin Tong, Liangliang Xin, Yamei Zhu, Jiang Yu · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28285)]  
  Design paradigm for Markovian-reasoning LLMs with constant-size state transfer and one-step transition pretraining, plus a dual-loop Transformer: an outer loop advances the reasoning state while an inner recurrent-depth loop allocates adaptive computation via shared weights and memory tokens. Conceptual, with initial feasibility evidence.

- **[Latent Fact Composition under Next-Token Training](https://arxiv.org/abs/2611.21921)**  
  Tianyi Zhang, Feiying Chen · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21921)]  
  Synthetic study of two-hop latent reasoning where the intermediate entity appears in no two-hop training example. A looped transformer, a standard transformer and DiscoLoop answer almost none; the Baton looped variants pass the intermediate entity as a token embedding, and two of three answer almost perfectly when trained on answers only.

- **[Best-of-Depth: Learning Exploratory Dynamics in Looped Transformers](https://arxiv.org/abs/2611.04663)**  
  Shota Takashiro, Takeshi Kojima, Masanori Koyama, Kohei Hayashi, et al. · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.04663)]  
  Best-of-Depth trains a recurrent trajectory as a candidate set by minimizing prediction loss across depths. On N-Queens completion coverage reaches 91.03% versus 45.75% for final-depth training; fine-tuning a pretrained looped LM also gives higher pooled code-generation success.

- **[Exploring Recurrent-Depth Language Models for Multitask Clinical Text Processing](https://arxiv.org/abs/2610.27559)**  
  Xi Yang, Guodong Liu, Cheng Peng, Kaleb Smith, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.27559)]  
  Jointly fine-tunes Ouro-1.4B-Thinking, Ouro-2.6B-Thinking, HRM-Text-1B, Qwen3-1.7B and Qwen3-8B on 9 clinical datasets and evaluates on four held-out ones. Ouro-1.4B-Thinking outperforms Qwen3-1.7B on 11 of 13 datasets.

- **[Inside the Loop: A Mechanistic Study of Looped Transformers on Permutation Traversal](https://arxiv.org/abs/2610.24135)**  
  Magnus Sesodia, Juil Sock, Philip Torr, Christian Schroeder de Witt · *NeurIPS 2026* · 2026-10-16 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.24135)] [[Code](https://github.com/magnus-sesodia/insidetheloop)] ![GitHub stars](https://img.shields.io/github/stars/magnus-sesodia/insidetheloop?style=social)  
  On directed permutation traversal, a looped transformer with a four-layer block iterated eight times solves the task in every seed, while an identically trained untied transformer of the same effective depth never does at the default setting. Probing and interventions show the loop advances through intermediate nodes in a staircase.

- **[Learning to Compute Is Not Learning to Retain or Reuse in Looped Transformers](https://arxiv.org/abs/2610.19768)**  
  Peilong Zhou, Hongtao Zhang, Yulong Huang, Cangyuan Li, et al. · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.19768)]  
  In in-context Mealy-machine execution, models trained to answer at loop 32 are fully correct but keep only 22% of answers at loop 64. Supervising one randomly chosen position per example keeps 99.8%; truncating gradients does not help. Retained answers are not necessarily reusable states.

- **[Test-Time Forecasting: Recurrent Depth Enables In-Context Dynamics Prediction](https://arxiv.org/abs/2610.19552)**  
  Jeffrey B. Lai, John Quinn, Anthony Bao, William Gilpin · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.19552)]  
  Links linear attention to extended dynamic mode decomposition to show looped transformers can emulate propagators in-context, then proposes Test-Time Forecasting where gradient descent iterations serve as recurrent depth. Lightweight models trained on ODEs and PDEs generalize to out-of-distribution dynamics during autoregressive rollout.

- **[Think Deep, Speak Once: Relit, A Recursive Latent Implicit Transformer Framework](https://arxiv.org/abs/2608.08113)**  
  Abhishek Panwar, Maheep Singh, Saksham Bansal · *Preprint* · 2026-08-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2608.08113)]  
  ReLIT augments a frozen TinyLlama-1.1B backbone with a lightweight trainable recursive block that iteratively refines latent state with adaptive halting. On the GLoRE logical reasoning benchmark it matches or outperforms larger models on ProofWriter and RuleTaker.

- **[OSU-NLP-Group/Loop-Think-Generalize](https://arxiv.org/abs/2604.07822)**  
  OSU NLP Group · *GitHub* · 2026-04-07 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2604.07822)] [[Code](https://github.com/OSU-NLP-Group/Loop-Think-Generalize)] ![GitHub stars](https://img.shields.io/github/stars/OSU-NLP-Group/Loop-Think-Generalize?style=social)  
  Code, data and select checkpoints for Loop, Think, & Generalize: Implicit Reasoning in Recurrent-Depth Transformers (COLM 2026), covering systematic generalization and recursion extrapolation, with training scripts for systematicity and depth extrapolation experiments.

</details>

<a id="interpretability-and-analysis"></a>

<details>
<summary><b>Interpretability and analysis (3)</b></summary>

- **[tawheedrony/loop_hidden_geom](https://github.com/tawheedrony/loop_hidden_geom)**  
  tawheedrony · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/tawheedrony/loop_hidden_geom)] ![GitHub stars](https://img.shields.io/github/stars/tawheedrony/loop_hidden_geom?style=social)  
  Tracks last-token hidden-state geometry through every layer application of six looped models and two non-looped models. Reports that only Huginn settles to a fixed state, and that deleting the top direction at pass boundaries in Nanbeige and Dory changes loss by less than 0.01 nats. Measured on next-token loss.

- **[The Dynamics of Channel Dominance in Looped Transformers](https://arxiv.org/abs/2612.21667)**  
  Not stated · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21667)]  
  Measures residual-channel dominance in six looped checkpoints and two nonrecurrent controls. Finds single-channel cross-domain dominance in five of six looped models, including all 6,641 test sequences in Ouro. Signed write interventions trace pass-to-pass transitions to cross-channel rival assistance.

- **[yongkyunlee/code-pointer-looped-transformers](https://github.com/yongkyunlee/code-pointer-looped-transformers)**  
  yongkyunlee · *GitHub* · 2026-12-07 · `💻 code / results`  
  [[Code](https://github.com/yongkyunlee/code-pointer-looped-transformers)] ![GitHub stars](https://img.shields.io/github/stars/yongkyunlee/code-pointer-looped-transformers?style=social)  
  Code and results behind the Code Pointer post on loop Transformers. Experiment folders cover shared-layer weight values, retrieval and tool-call tasks, depth sweeps past trained depth for Ouro, Huginn and a regular Qwen, state-stability tests, rule tracing beyond training length, and looped mixture-of-experts routing.

</details>

## ⚙️ Efficiency & Training

*Making loops practical.*

<a id="training-stability"></a>

<details>
<summary><b>Training stability (38)</b></summary>

- **[davidghatley/llg-lab](https://github.com/davidghatley/llg-lab)**  
  davidghatley · *GitHub* · 2026-12-31 · `💻 code / results`  
  [[Code](https://github.com/davidghatley/llg-lab)] ![GitHub stars](https://img.shields.io/github/stars/davidghatley/llg-lab?style=social)  
  Independent replication, ablation and Triton kernel-fusion study of MarsMV4 and Spinor Loop Transformer on one RTX 3060. Runs unconfounded controls at ~3.65M parameters (1 Prelude, 3 tied Core, 1 Coda) on character-level TinyStories. Val BPC at R=3 is 1.2057 for E0_adamw and 1.1611 for E0_mp2s_huginn_damped.

- **[RevMomLoop: Exact O(1)-Activation-Memory Full-Depth Backpropagation for Looped Transformers via Unit-Gain Momentum Reversibility](https://github.com/invram-labs/revmom-loop)**  
  InVRAM Labs · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/invram-labs/revmom-loop)] ![GitHub stars](https://img.shields.io/github/stars/invram-labs/revmom-loop?style=social)  
  Lifts the looped transformer residual stream into a damped heavy-ball system with a velocity state. States are reconstructed algebraically in the backward pass, so no per-step activations are cached. At R=128 (B=8, T=256, D=384, RTX 3060) it uses 2.94x less activation VRAM than per-step torch.utils.checkpoint (154.4 MB vs. 454.3 MB). It reports gradient cosine similarity of 1.0000000.

- **[Loop Connections: Improving In-Context Learning with Layer-Wise Memory](https://arxiv.org/abs/2612.48093)**  
  Xianhe Chen, Hao Chen, Yucheng Xia, Yihong Dong · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48093)]  
  Introduces LT-LC, a looped transformer that links each layer's update in one loop to its input in the next. Proves lower population risk and faster training than standard looped transformers in in-context linear regression, and bounds hidden-state norms. Experiments cover numerical in-context learning and language modelling.

- **[From Non-Local Open Spinor Dynamics to the Looped Transformer](https://github.com/evaccorp/spinor_loop_transformer)**  
  Gemini Neon, Korobochka · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/evaccorp/spinor_loop_transformer)] ![GitHub stars](https://img.shields.io/github/stars/evaccorp/spinor_loop_transformer?style=social)  
  Derives a Loop Spinor Transformer from open spinor dynamics. On a 9.8M weight-tied benchmark at 4K context, it reports 1.8805 bpc at R=3 vs 1.8997 for a RoPE+SwiGLU+RMSNorm baseline, and 1.8340 vs 2.0439 at 64K zero-shot. The authors call it a conceptual LLM-generated draft.

- **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397)**  
  Yecheng Wu, Song Han, Han Cai · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44397)] [[Code](https://github.com/jet-ai-projects/ReDAPT)] ![GitHub stars](https://img.shields.io/github/stars/jet-ai-projects/ReDAPT?style=social)  
  Two-stage pipeline (SFT, then on-policy distillation) converting post-trained Transformers into looped models with three passes through middle layers. Applied to six Qwen3, OLMo 3 and Ministral 3 models (1.7B to 30B MoE). Average gains are 13.4 points on competition math and 19.3 points on code.

- **[demartinogiuseppe/loopwise](https://github.com/demartinogiuseppe/loopwise)**  
  demartinogiuseppe · *GitHub* · 2026-12-17 · `💻 code / results`  
  [[Code](https://github.com/demartinogiuseppe/loopwise)] ![GitHub stars](https://img.shields.io/github/stars/demartinogiuseppe/loopwise?style=social)  
  PEFT-style adapter that turns a Hugging Face decoder-only LLM into a prelude/looped-core/coda model, with a probe estimating quality cost before training and an unrolled export. On Qwen2.5-3B, 1000 steps on a Kaggle T4 remove 19% of parameters at ×1.19 WikiText-2 perplexity.

- **[Orthogonal Looped Transformer](https://arxiv.org/abs/2612.24410)**  
  Not stated · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24410)]  
  OLT constrains each attention and MLP update to be orthogonal to the hidden state entering that branch. At matched token budgets it lowers validation perplexity at 4 and 8 loops across four backbones (81M to 330M parameters) and improves mean five-shot accuracy across 11 tasks at 8 loops.

- **[Outsider565/LoopMuP](https://arxiv.org/abs/2606.18524)**  
  Outsider565 · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2606.18524)] [[Code](https://github.com/Outsider565/LoopMuP)] ![GitHub stars](https://img.shields.io/github/stars/Outsider565/LoopMuP?style=social)  
  Package implementing Loop-μP, which combines residual scaling with width and depth parameterization for Transformers that repeat a shared stack of layers. Includes Llama and nanoGPT reproduction experiments, diagnostics and tests.

- **[LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models](https://arxiv.org/abs/2612.12385)**  
  *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12385)]  
  Knowledge distillation for looped language models that accounts for recurrent computation. Readouts at different recurrent depths produce reasoning trajectories of different lengths, so a single teacher trajectory gives uneven supervision across loops. The method is student-aware.

- **[DeltaLoop: Controlling Residual Writes in Looped Transformers](https://arxiv.org/abs/2612.22671)**  
  Not stated · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22671)]  
  Finds that under weight sharing, repeated passes through the same attention layers produce highly aligned updates. Combined with selective residual routing these cause norm spikes and directional collapse across unrelated inputs. DeltaLoop controls the direction and magnitude of residual writes.

- **[me-daniel/Schleife](https://github.com/me-daniel/Schleife)**  
  me-daniel · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/me-daniel/Schleife)] ![GitHub stars](https://img.shields.io/github/stars/me-daniel/Schleife?style=social)  
  Small transformers trained from scratch on TinyStories comparing a looped model (4 blocks run 3 times, 8.65M params) with deep, shallow and thin baselines. Seed 17 test loss in nats per token: looped 1.5431, shallow 1.5982, thin 1.5787, deep 1.4811. Also reports decode time per token.

- **[alifejon/looped-transformer](https://github.com/alifejon/looped-transformer)**  
  alifejon · *GitHub* · 2026-12-06 · `💻 code / results`  
  [[Code](https://github.com/alifejon/looped-transformer)] [[Model](https://huggingface.co/alifejon/kanana-1.5-2.1b-looped-ttc-v2)] ![GitHub stars](https://img.shields.io/github/stars/alifejon/looped-transformer?style=social)  
  Converts standard Transformer LLMs (HyperCLOVAX-SEED-0.5B, kanana-1.5-2.1b) into looped transformers on Apple Silicon (MLX). Runs hypothesis tests, zero-shot and uptrained ablations, and six-benchmark comparisons. The looped TTC v2 models report mean scores of 54.46% to 55.25% (0.5B) and 64.02% to 66.36% (2.1B).

- **[joshhu/looped-qwen4-4spark](https://github.com/joshhu/looped-qwen4-4spark)**  
  *GitHub* · 2026-12-06 · `💻 code / results`  
  [[Code](https://github.com/joshhu/looped-qwen4-4spark)] [[Model](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)] ![GitHub stars](https://img.shields.io/github/stars/joshhu/looped-qwen4-4spark?style=social)  
  Guide and scripts to retrofit Qwen4-35B-A3B-FP8 into a Looped Transformer on four DGX Spark machines, reproducing Looped-Qwen4-35B-A3B. Original weights stay frozen; about 26M new parameters (under 0.1%) are trained. Covers self-distillation, anchors, training, evaluation and vLLM deployment. Training was still in progress.

- **[xupremix/looped-ablation](https://github.com/xupremix/looped-ablation)**  
  xupremix · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/xupremix/looped-ablation)] ![GitHub stars](https://img.shields.io/github/stars/xupremix/looped-ablation?style=social)  
  Ablation comparing 4-layer looped transformer variants (unbounded, normed, gated workspace with deep supervision) against 4L and 16L baselines on four synthetic tasks, run on an RTX 3060. The gated deep-supervision variant (13.74M params, T=4) reports 63.25% ID and 29.83% OOD exact match, versus 16.08% OOD for the 50.65M-param Deep-16L baseline.

- **[iancuuandrei/birkhoff-inkling](https://github.com/iancuuandrei/birkhoff-inkling)**  
  iancuuandrei · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Code](https://github.com/iancuuandrei/birkhoff-inkling)] ![GitHub stars](https://img.shields.io/github/stars/iancuuandrei/birkhoff-inkling?style=social)  
  Single-GPU pretraining and iso-FLOPs ablation suite for a 16-layer looped Transformer (4 prelude + 8 shared core looped 3 times + 4 coda = 32 logical layers). Uses doubly stochastic Birkhoff hyper-connections to keep residuals stable across loops, plus N-gram hash memory. Five models trained on FineWeb10B are compared with a standard 32-layer baseline.

- **[Do Looped Transformers Forget More?](https://github.com/vincentlarkin/looping-transformers-paper)**  
  vincentlarkin · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Code](https://github.com/vincentlarkin/looping-transformers-paper)] ![GitHub stars](https://img.shields.io/github/stars/vincentlarkin/looping-transformers-paper?style=social)  
  Code, logs and results comparing catastrophic forgetting in GPT-2-style models under continual pretraining on four months of TemporalWiki edits. A looped model (3 layers × 4 loops) is compared with dense models of equal parameters and equal compute. Three-month forgetting is 0.749 ± 0.044 looped, 0.627 ± 0.004 dense 3-layer and 0.836 ± 0.022 dense 12-layer, over three seeds.

- **[Rectifying Latent Dynamics inside Looped Transformers](https://arxiv.org/abs/2611.37814)**  
  Jizhihui Liu, Mingyue Guo, Jinpeng Wang, Lu Wang, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37814)]  
  Proposes RLD with a Recurrent Depth Modulator, Latent Residual Rectifier and Update Clipping, using fewer than 5M trainable parameters. Evaluated on 18 benchmarks; for looped language models, standard SFT drops 77.2% on GSM8k beyond training depth, while RLD loses 0.8% of the highest score.

- **[Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals](https://arxiv.org/abs/2611.36567)**  
  Yiran Xu, Yawen Luo, Hanwen Jiang, Chongjian Ge, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36567)]  
  Pretraining recipe combining normalized module-wise and visit-wise residual coefficients with hyperparameter transfer across recurrence counts and unique depths, adding no learned parameters. Tested on language pretraining, 3D reconstruction, class-to-image and text-to-image generation. In 3D reconstruction it uses 34.6% fewer parameters at matched encoder compute.

- **[Scaling Looped MoE Language Models under Matched Budgets: Information Flow and Parameter Allocation](https://arxiv.org/abs/2611.34276)**  
  Shipeng Bai, Jiayu Qin, Hong Liu, Xili Wang, et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34276)]  
  Gated inner-loop state updates and a cross-stage residual, plus a configuration with a single-pass Core of 25%-35% of unrolled depth and saved parameters reallocated to extra routed experts. After 1T tokens, 69B MLA and 51B KDA MoE models beat budget-matched non-recurrent baselines by 1.16 and 2.29 percentage points on average across four benchmarks.

- **[Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals](https://arxiv.org/abs/2611.31094)**  
  Xuanlei Zhao, Hailun Xu, Kai Wang, Yang Luo, et al. · *Preprint* · 2026-11-23 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.31094)] [[Code](https://github.com/NUS-HPC-AI-Lab/LoopRes)] ![GitHub stars](https://img.shields.io/github/stars/NUS-HPC-AI-Lab/LoopRes?style=social)  
  LoopRes lets each looped layer attend to earlier loops' outputs with trainable loop-aware keys and a residual window of the latest W loops. Across 6 pretrained LLMs and 9 benchmarks, at 2x compute it improves Qwen3-1.7B-Base by 29.1% over SFT.

- **[Loop-Count Schedules in Looped Transformers: An Empirical Study](https://arxiv.org/abs/2611.29704)**  
  Konstantin Kolokolov · *Preprint* · 2026-11-22 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.29704)] ![GitHub stars](https://img.shields.io/github/stars/kvoyager/gatedloop-transformer?style=social)  
  Controlled ladder of 46M-110M models on 2B tokens with learned residual gates and three loop-count schedules. Sampling R from {2,3,4} gives 2.909 nats against 2.951 for a parameter-matched plain model, and degrades by 0.038 nats when run at twice its trained depth.

- **[ReLoop: 2 Scalars (8 Bytes) Fix Deep Looped Transformers](https://github.com/yanghu819/ReLoop)**  
  yanghu819 · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/yanghu819/ReLoop)] ![GitHub stars](https://img.shields.io/github/stars/yanghu819/ReLoop?style=social)  
  A looped-transformer residual update with two learned scalars. On a 866M model with R=8, paired against a fixed-recursive baseline, validation loss falls from 2.55535 to 2.45869. At test depth r=32 it stays at 2.4894.

- **[Rectified Looped Transformer](https://arxiv.org/abs/2611.16265)**  
  Musheng Li, Jiawei Zhang, Ziyuan Liu, Yuantao Gu · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16265)] [[Code](https://github.com/Liusuthu/Rectified-Looped-Transformer)] ![GitHub stars](https://img.shields.io/github/stars/Liusuthu/Rectified-Looped-Transformer?style=social)  
  Forms each loop's next input by linearly interpolating between the current state and its prediction, inspired by flow-based modeling, with no extra parameters. Proves bounded state magnitudes and reduced worst-case perturbation amplification; achieves lower perplexity than a standard looped Transformer at matched training and inference depths.

- **[Loopback Transformer: Towards a Unified View of Residual Looped Transformers](https://arxiv.org/abs/2611.07226)**  
  Xuan Ouyang, Zefan Cai, Chenlong Zhang, Cheng Luo, et al. · *Preprint* · 2026-11-04 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.07226)] [[Code](https://github.com/yancyou/Loopback)] ![GitHub stars](https://img.shields.io/github/stars/yancyou/Loopback?style=social)  
  Depth-memory view of residuals in looped Transformers: geometric decay sets total update weight and attention allocates it across updates. On ClimbMix it reaches lower validation loss than standard Transformers with 40-75% of their Transformer parameters at reference scales from 191M to 3B.

- **[Loop Before You Leap: What Recurrent Depth Can and Cannot Buy in Data-Limited Pretraining](https://arxiv.org/abs/2611.06206)**  
  Daichi Hotta, Yohei Kobashi, Takeshi Kojima, Yusuke Iwasawa, et al. · *BabyLM Challenge 2026* · 2026-11-04 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.06206)]  
  Compares standard and looped Transformers under a 100M-word budget. A 12-layer stack repeated four times exceeds a standard 48-layer Transformer by 5.4 BLiMP percentage points at matched inference compute; multimodal training lowers BLiMP accuracy by about 3.8 points in both architectures.

- **[ARLoop: Fully-Open Pre-trained Looped Transformers with Attention Residuals](https://arxiv.org/abs/2611.05234)**  
  Yuekun Yao, Yupei Du, Dawei Zhu, Huan Sun · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05234)]  
  Looped architecture aggregating layer inputs via attention over depth; sliding-window depth attention matches or outperforms full-history attention. A 1.2B model pretrained on 0.5T tokens with three recurrences outperforms Huginn-3.5B across all evaluated tasks.

- **[UpLoop: Training Looped Transformers via Upcycling at No Extra Pretraining Compute](https://arxiv.org/abs/2610.41720)**  
  Cheng Liang, Tengfei Zhang, Ya Zhang, Yanfeng Wang, et al. · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.41720)]  
  Pretraining schedule that starts shallow, grows depth by copying layers, and spends saved compute on repeated execution of a shared middle block, matching a dense baseline in parameters, tokens and FLOPs. At 1.3B parameters the average over 22 downstream tasks rises from 22.99 to 27.52.

- **[How to Loop Your Transformer: Loop Scaling, Specialization, and Parallel Inference](https://arxiv.org/abs/2610.40325)**  
  Chanakya Ekbote, Artidoro Pagnoni, Devendra Singh Sachan, Shruti Bhosale, et al. · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40325)]  
  Studies which parts to loop, how many loops and how information passes between loops, in dense decoder-only models up to 1B parameters, 155B tokens and 32 loops. Looping the full transformer is strongest at fixed parameters; loop-specific low-rank adapters help; a normalization fix restores Parallel Loop Transformer quality.

- **[StateLoop: Persistent State for Looped Transformers](https://arxiv.org/abs/2610.35544)**  
  Feichen Song, Boyi Zeng, He Li, Shixiang Song, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.35544)]  
  Maintains one additional gated persistent state per token across loop iterations, projected back and added to the backbone output. Reduces Pile perplexity and improves average accuracy across eight zero-shot tasks over vanilla looped models, with the perplexity advantage growing with trained loop depth.

- **[How Much Gradient Does Truncated Backprop Lose in Looped Transformers?](https://arxiv.org/abs/2610.28871)**  
  Aur Shalev Merin · *Preprint* · 2026-10-20 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.28871)] [[Code](https://github.com/Aur-Shalev-Merin/lost-gradient-looped-transformers)] ![GitHub stars](https://img.shields.io/github/stars/Aur-Shalev-Merin/lost-gradient-looped-transformers?style=social)  
  Measures exactly the weight gradient discarded by truncating backprop to the last k loops, on nine looped language models. The lost gradient changes within about 0.03 from 32 to 64 loops on three models; on Ouro, keeping two of four loops loses 81% of the final output's gradient.

- **[Asymmetric Looped Transformers: Fixed Global Representations for an Iterative Decoder](https://arxiv.org/abs/2610.28489)**  
  Cheng Liang, Tengfei Zhang, Wenjie DU, Jianyu Wu, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.28489)]  
  AsymLoop separates a single-pass causal encoder producing fixed global KV caches from a weight-tied recurrent decoder, with joint attention over both sources. At 1B, average zero-shot accuracy across seven commonsense benchmarks improves from 49.58% to 50.85% over Full Loop at matched effective depth and tokens.

- **[Truncate or Not? A Scaling Study of Looped Transformers with Truncated Backpropagation](https://arxiv.org/abs/2610.26030)**  
  Xuyuan Xiong, Siyu Chen, Zihan Shao, Yue Su, et al. · *Preprint* · 2026-10-19 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.26030)] [[Code](https://github.com/xjxyys/Truncate-or-Not)] ![GitHub stars](https://img.shields.io/github/stars/xjxyys/Truncate-or-Not?style=social)  
  Nearly 600 runs varying model size, tokens and forward and backward loop counts, fitted with a law using effective parameters. Full BPTT through fewer loops beats truncated settings at matched compute; two fully trained loops reach lower validation loss than the compute-optimal non-looped model with about 27% fewer non-embedding parameters and 8% more compute.

- **[Causal Latent Workspaces for Looped Transformers](https://arxiv.org/abs/2610.22796)**  
  Ilia Zaznov · *Preprint* · 2026-10-16 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.22796)] [[Code](https://github.com/izaznov/causal-latent-workspace-transformer)] ![GitHub stars](https://img.shields.io/github/stars/izaznov/causal-latent-workspace-transformer?style=social)  
  Anchored four-round shared-depth architecture where each position writes gated vectors into prefix-specific latent slots and retrieves a summary before each block application. Best mean held-out perplexity in five of six settings; at 101.71M parameters reaches 2.7820, 2.7843 and 1.6823 on WikiText-103 raw, enwik8 and TinyStories.

- **[Adaptive-Depth Is a Finishing Stage](https://arxiv.org/abs/2610.14252)**  
  Andrei Piterbarg, Sean McLeish, Dhruv Pai, Benjamin Keigwin · *NeurIPS 2026 AXIOM Workshop* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.14252)]  
  Fixed-first training varies depth only in a short final phase. At 200M parameters, fixed depth 2 for the first 67% reduces modeled training compute by 45% with NLL within 0.5%; at 1B, initial depth 4 reduces modeled compute by 31% to 37% and wall-clock time by 32% to 39%.

- **[Scaling to Tens of Thousands of Test-Time Iterations with Loop-Native Attention Residuals](https://arxiv.org/abs/2610.11570)**  
  Pengxiang Li, Dilxat Muhtar, Di He, Guinan Su, et al. · *Preprint* · 2026-10-08 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.11570)] [[Code](https://github.com/pixeli99/InfiLoop)] ![GitHub stars](https://img.shields.io/github/stars/pixeli99/InfiLoop?style=social)  
  InfiLoop is a loop-native residual connection combining content-based weighting with learned temporal decay and an exact streaming recurrence with constant memory. A 7M-parameter model reaches 97.9% exact accuracy on Sudoku-Extreme and 13.6% pass@2 on ARC-AGI-2, improving beyond 20,000 effective steps on Sudoku-Extreme.

- **[open-loopify](https://github.com/tongyao-zhu/open-loopify)**  
  tongyao-zhu · *GitHub* · 2026-10-07 · `💻 code / results`  
  [[Code](https://github.com/tongyao-zhu/open-loopify)] [[Model](https://huggingface.co/tyzhu/open-loopify-Qwen3-4B)] ![GitHub stars](https://img.shields.io/github/stars/tongyao-zhu/open-loopify?style=social)  
  Training, evaluation and export pipeline that loops a span of a pretrained model's layers, with a dense control. Qwen3-4B-Base with layers 13–21 looped 3x, mid-trained on 1.57B reasoning tokens, goes from 9.6 to 42.5 on AIME 2024.

- **[Gated Recurrent Transformers: Expressive Depth through Recurrent Modulation](https://arxiv.org/abs/2608.15062)**  
  Amr Hegazy, Amr Alanwar, Mostafa Elhoushi · *Preprint* · 2026-08-15 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2608.15062)] [[Code](https://github.com/Amr-Hegazy1/gated-recurrent-transformer)] ![GitHub stars](https://img.shields.io/github/stars/Amr-Hegazy1/gated-recurrent-transformer?style=social)  
  A shared core iterated R times between prelude and coda blocks, with a lightweight projection and elementwise update gate conditioned on hidden state, prelude output and per-step noise. Under isoFLOPS a 3-layer model matches a 12-layer GPT-2 Small baseline; at large scale it uses 63% fewer parameters and 59% less peak decoding memory.

- **[Mimir: A Sub-2B Hierarchical Reasoning Model Trained on Permissible Data Punches Above Its Weight Class](https://arxiv.org/abs/2608.13517)**  
  Peter Schneider-Kamp, Jacob Nielsen, Gianluca Barmina, Danial Namazifard, et al. · *Preprint* · 2026-08-13 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2608.13517)] [[Code](https://github.com/schneiderkamplab/HRM-Text)] ![GitHub stars](https://img.shields.io/github/stars/schneiderkamplab/HRM-Text?style=social)  
  A 1.78B-parameter recurrent-depth transformer (HRM-Text) with interleaved low-level and high-level stacks, trained from scratch on a curated permissible mixture of 161 datasets and 70.5B tokens per epoch. Mimir v1.5 attains the highest average of sub-2B models across 20 benchmarks, outperforming HRM-Text 1B and Ouro 1.4B and 2.6B.

</details>

<a id="inference-efficiency"></a>

<details>
<summary><b>Inference efficiency (53)</b></summary>

- **[PassFlow: Serving Looped LMs One Pass at a Time](https://arxiv.org/abs/2612.49994)**  
  Ruiyang Ding, Zhicheng Xu, Xianlong Lv, Yuze Sun · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49994)]  
  Distributed serving system that partitions the unrolled looped model by layer invocation and schedules one recurrent pass at a time. For four-pass Dory with a 256K prompt on eight H20 GPUs, it decodes 2.07x as fast as elastic sequence parallelism, with 18.2% longer time to first token.

- **[Foresighter: Thinking Beyond the Next Token](https://arxiv.org/abs/2612.47510)**  
  Zihan Shao, Siyu Chen, Xuyuan Xiong, Jianliang He, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47510)]  
  Foresighter forms a soft draft of the next token. A second pass through the same backbone conditions on the draft and predicts what follows. The pass reuses the prefix KV and discards its temporary KV. With full-parameter SFT of Qwen3.5-2B, mean accuracy on 22 tasks rises 0.97 points over standard SFT and 1.48 points over looping with shared KV.

- **[linyewei526/RelayLoop](https://github.com/linyewei526/RelayLoop)**  
  linyewei526 · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/linyewei526/RelayLoop)] [[Project](https://relayloop.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/linyewei526/RelayLoop?style=social)  
  Splits a looped transformer's recurrent computation across two GPUs for speculative decoding, using existing DFlash2 weights without training. On VarLoop with five loops and early verification after Loop 2, it reaches 3.99x decode throughput of autoregressive decoding and 1.50x DFlash2 with one request.

- **[spear34000/coil](https://github.com/spear34000/coil)**  
  spear34000 · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/spear34000/coil)] ![GitHub stars](https://img.shields.io/github/stars/spear34000/coil?style=social)  
  CPU-first looped transformer with a shared core block and per-token early exit. Re-implements RRT, Ouro, MoR and Huginn in one codebase (2 seeds, WikiText-103 bytes). Coil+ averages 1.944 bpc. Early exit cut average loops from 6 to 3 with 1.75x faster CPU decode and no quality loss.

- **[LeapStep: Learning to Reduce Recurrent Computation in Looped Transformers](https://arxiv.org/abs/2612.45988)**  
  Xuanqi Zhang, Yushu Li, Jiaqi Liu, Xiaoxiao Li · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45988)] [[Project](https://leapstep-loop.github.io/leapstep/)]  
  Finds that a linear map of the first residual explains 23% to 83% of the next update's variance across eight looped models. LeapStep predicts remaining displacement from early residuals. On Huginn (3.5B), over four math benchmarks, it cuts decoding depth by 33.9% versus native early exit. At batch size 16 it gives 1.95x over native early exit.

- **[sunshy-1/LoopedSpec-Bench](https://github.com/sunshy-1/LoopedSpec-Bench)**  
  sunshy-1 · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/sunshy-1/LoopedSpec-Bench)] ![GitHub stars](https://img.shields.io/github/stars/sunshy-1/LoopedSpec-Bench?style=social)  
  'The Generalist Edge': compares four general-purpose and five loop-aware speculative decoding methods across model families, math and code tasks, and serving loads. In each setting tested, the fastest method is a trained parallel drafter designed for conventional transformers.

- **[TransLoopMPC: Model Predictive Control of Internal Computational Dynamics in Looped Transformers](https://arxiv.org/abs/2612.45637)**  
  Athanasios Zeris · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45637)]  
  Applies model predictive control at recurrent boundaries of the pretrained Ouro looped language model. It adjusts attention and feed-forward residual gains at inference without retraining, using an identified dynamical model. Answer accuracy improves slightly over nominal inference in evaluated samples; an advantage over simpler controllers is not established.

- **[U-Loop: Rethinking Recurrent Computation in Looped Transformers](https://arxiv.org/abs/2612.41726)**  
  Yanzuo Jiang, Tonghan Wang · *Preprint* · 2026-12-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41726)]  
  Training-free looped architecture where recurrent spans contract and expand across iterations with a shared terminal layer. Entropy-Aware Recurrent Scheduling ranks schedules offline. On four frozen models and nine benchmarks it has the highest average accuracy per model, e.g. +6.64 pp HotpotQA on Qwen3-1.7B and +4.60 pp MATH-500 on Llama-3.2-3B.

- **[LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080)**  
  *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17080)]  
  Cuts prefill compute and persistent KV nearly in half for looped transformers without rewriting the Prelude-Core-Coda backbone or adding parameters. Addresses time to first token inflated by running every prompt token through all R rounds, and per-round KV caches limiting concurrency.

- **[MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](https://arxiv.org/abs/2612.15467)**  
  *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15467)]  
  Serves looped language models at mixed recurrence depths, using the accuracy-latency trade-off of varying depth to fit requests with different compute budgets. Combines model-side quality improvements at target depths with system-side loop-level scheduling.

- **[LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models](https://arxiv.org/abs/2612.15005)**  
  *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15005)]  
  Training-free activation sparsity for looped language models. Selects input channels per projection while exploiting the projection weights shared across adjacent loop steps, unlike prior methods that select channels independently at each step. Aims to reduce decoding latency from repeated passes.

- **[Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students](https://arxiv.org/abs/2612.26865)**  
  Not stated · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26865)]  
  Unrolls t loops of a pretrained looped model such as Ouro or Huginn into t untied block copies, forming an ordinary feed-forward transformer. Trains it toward the teacher's full-loop behaviour with a rank-32 adapter per block, fitted on gold-labelled multiple-choice data.

- **[LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models](https://arxiv.org/abs/2612.26350)**  
  Not stated · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26350)]  
  A self-speculative decoder for looped transformers. Trained low-rank adapters applied only at temporary noise positions let the target model's own shallow loops predict several future tokens in parallel, so early-loop predictions hide more decoding latency.

- **[LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533)**  
  *Preprint* · 2026-12-13 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.11533)] [[Code](https://github.com/haiquanlu/LoopMax)] ![GitHub stars](https://img.shields.io/github/stars/haiquanlu/LoopMax?style=social)  
  Speculative decoding framework for looped transformers, which have higher decoding latency than standard transformers of similar size. Addresses draft-target mismatches that shorten the accepted prefix and limit speedups when the draft is verified against the full-depth target.

- **[LoopDelta: Internal Bit Allocation for Cross-Loop Residual KV Codecs](https://arxiv.org/abs/2612.21564)**  
  Not stated · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21564)]  
  Compresses per-loop KV caches of looped transformers by storing a shared anchor and encoding other loops as residuals. LoopDelta chooses where to spend bits without rerunning the model per candidate, by perturbing each loop to measure output sensitivity to cache errors.

- **[LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs](https://arxiv.org/abs/2612.08874)**  
  *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.08874)]  
  System for lossless acceleration of looped transformer decoding on mobile NPUs. Targets sequential dependencies between draft tokens that limit NPU parallelism, and the extra KV cache access cost of running different loop depths in a single NPU call.

- **[TALA: Token-Anchored Latent Attention — Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents](https://github.com/ddshif/TALA)**  
  ddshif · *Preprint* · 2026-12-06 · `📝 preprint`  
  [[Code](https://github.com/ddshif/TALA)] [[Project](https://ddshif.github.io/TALA/)] ![GitHub stars](https://img.shields.io/github/stars/ddshif/TALA?style=social)  
  Shares a token-derived KV Base latent across all layers and recursions, plus compact stage-specific latents. In a 12-layer, four-recursion study, full-stack Base sharing lowers validation NLL from 2.982 to 2.941 and cuts KV storage by about 44% against layer-private Bases.

- **[A-Caner-Turer/looped-transformer-esp32s3](https://github.com/A-Caner-Turer/looped-transformer-esp32s3)**  
  A-Caner-Turer · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/A-Caner-Turer/looped-transformer-esp32s3)] ![GitHub stars](https://img.shields.io/github/stars/A-Caner-Turer/looped-transformer-esp32s3?style=social)  
  Runs weight-shared looped transformers on an ESP32-S3 N16R8 microcontroller. Compares SRAM vs PSRAM placement, INT8/W4A8 quantization, Xtensa PIE SIMD tiling, early exit and TinyML baselines on four time-series and control benchmarks. In single-token streaming at d=96, the 1x6 looped model fits in SRAM and runs at 93.1 Hz, vs 49.2 Hz for a standard 6-layer model in PSRAM.

- **[llevadot11/quantizing-looped-transformers](https://github.com/llevadot11/quantizing-looped-transformers)**  
  llevadot11 · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/llevadot11/quantizing-looped-transformers)] ![GitHub stars](https://img.shields.io/github/stars/llevadot11/quantizing-looped-transformers?style=social)  
  Controlled CPU study of how post-training quantization error propagates in looped transformers on k-hop pointer chasing, using 12 models (51k–301k parameters, 4 architectures × 3 seeds). With 3-bit weights, accuracy on unseen k at T=12 is 63.6% (FP32: 97.4%). Per-loop activation calibration with 4-bit activations raises a random-depth looped model from 81.6% to 95.9%.

- **[LoopedTransformer — CPU-first recurrent-depth AI](https://github.com/rsasaki0109/LoopedTransformer)**  
  rsasaki0109 · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/rsasaki0109/LoopedTransformer)] ![GitHub stars](https://img.shields.io/github/stars/rsasaki0109/LoopedTransformer?style=social)  
  A CPU-only platform that compares looped and non-looped transformers at up to 1.6M parameters and reports cost next to accuracy. On addition, 1 layer × 8 loops beats 1 layer (1.00 vs 0.66). Random-depth training with confidence halting reaches 99.5% using 3.4 loops instead of 8. Per-loop checkpointing cuts training memory by 60%. No model learned parity or pointer chasing.

- **[CED-Loop: Depth Looping for Memory-Bound Decoder Inference](https://arxiv.org/abs/2612.07005)**  
  ZTE Corporation · *Preprint* · 2026-12-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.07005)]  
  Combines a Causal Encoder-Decoder with decoder blocks executed r times in place, using per-step normalizations, residual scalers, a loop embedding and one global KV projection. Distinct decoder parameters fall roughly r-fold at equal logical depth and per-token FLOPs; authors report no noticeable degradation in quality or convergence.

- **[BrogliElettorali/Looper](https://github.com/BrogliElettorali/Looper)**  
  BrogliElettorali · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Code](https://github.com/BrogliElettorali/Looper)] [[Model](https://huggingface.co/UnfitRuler/Looped-Qwen3.6-35B-A3B-MLX)] ![GitHub stars](https://img.shields.io/github/stars/BrogliElettorali/Looper?style=social)  
  Adds looping to frozen 4-bit Qwen3.6-35B-A3B in MLX: layers 12–27 run T times, trained through a 17.8M-parameter adapter, with DFlash2 speculative decoding. On 40 tasks (HumanEval, GSM8K, tool calls), stock T=1 scores 18/40 (14 HumanEval cap hits) and looped T=2+CD 37/40. The baseline has no adapter.

- **[LoopD: Diffusion Drafting for Looped Language Models](https://arxiv.org/abs/2612.03418)**  
  Max Planck Institute for Intelligent Systems; ELLIS Institute Tübingen; Tübingen AI Center · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.03418)]  
  Self-speculative decoding for looped LMs. One shallow loop with low-rank adapters drafts a block of tokens in parallel as a diffusion drafter, and a token-tree scheduler overlaps drafting with verification at deeper depths. On Ouro-1.4B with greedy decoding: up to 5.76× speedup with bitwise-identical outputs and up to 8.7× fewer sequential recurrence steps.

- **[Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers](https://arxiv.org/abs/2612.00989)**  
  Peihao Yang, Bo Gao, Teng Ma, Tinghe Zhu, et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.00989)]  
  Studies native self-speculation for loop transformers: drafts come from fewer loop iterations, and full-depth verification keeps the target distribution. Reports mean vLLM speedups of 1.85× on Huginn, 1.93× on Parcae and 1.83× on Ouro, across four benchmarks with target depths of 4 to 32. On Huginn's HumanEval and MT-Bench workloads, a trained EAGLE-1 drafter is faster at depth 8.

- **[Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents](https://arxiv.org/abs/2611.39694)**  
  Dehong Zheng, Tong Zhu, Yunkai Chai, Xiaoyang Chen, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39694)]  
  Proposes Token-Anchored Latent Attention (TALA), which shares a base latent derived from each token's initial representation across all layers and recursions, plus compact stage latents. Versus vanilla looped Transformers in equal-token pretraining, it reports about 12× KV cache compression and 28.4% fewer training FLOPs, with lower validation NLL.

- **[Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2611.40037)**  
  Ziyang Ma, Zihong Zhang, Tinghao Dong, Zuchao Li, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40037)]  
  LoopAhead is a training-free decoding framework for looped transformers. It uses early bonus logits to sustain longer drafts, and advances them through the pipeline as blocks with shallow tree verification. Across six models and five benchmarks it reports average speedups of 3.75-7.97x over SGLang autoregressive decoding under greedy generation.

- **[zZzZ9zZ9/LoopCache](https://github.com/zZzZ9zZ9/LoopCache)**  
  zZzZ9zZ9 · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/zZzZ9zZ9/LoopCache)] ![GitHub stars](https://img.shields.io/github/stars/zZzZ9zZ9/LoopCache?style=social)  
  Self-speculative decoding for looped transformers at long context. Intermediate loops draft tokens while the model verifies earlier positions, with confidence-gated draft updates, rotating prefix KV cache and shallow-layer KV selection. CLI supports Ouro-1.4B/2.6B, Huginn-3.5B and Raven variants, with Triton kernels and CUDA Graphs.

- **[Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting](https://arxiv.org/abs/2611.38273)**  
  Jiajun Fan, Ziwen Wang, Neil He, Changyi Yang, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38273)]  
  A language model agent receives a looped transformer's weights in a sandbox and a fixed budget of forward requests, then edits the weights (gain scaling plus a readout edit on five hesitation tokens) without retraining. On the manufactured Ouro model, relative gain on held-out math grows from 6% at three loops to 72% at sixteen.

- **[acidtib/bucle](https://github.com/acidtib/bucle)**  
  acidtib · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/acidtib/bucle)] ![GitHub stars](https://img.shields.io/github/stars/acidtib/bucle?style=social)  
  Inference engine for looped models, written in Rust and CUDA. Runs Inkling 2 Mini GGUF quants on Pascal GPUs and serves OpenAI and Anthropic APIs. Reports UD-Q4_K_XL decode of 20.2–32.1 tok/s at 1x on GTX 1080, P100 and P40. Q4 quants pick the same top-1 token as Q8_0 96.7–96.8% of the time.

- **[LoopCache: Accelerating Long-Context Self-Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2611.24301)**  
  Peking University · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.24301)]  
  Self-speculative decoding with confidence-guided dynamic draft updating and a cyclic loop KV cache that restricts per-step KV traffic to a single loop. Reports average 10.25x and 14.56x speedup over WaveFront Decoding and LoopSpec.

- **[InfuseLoop: Cross-Trajectory Latent Injection for Scalable Parallel Looped Transformers](https://arxiv.org/abs/2611.22426)**  
  Zhaofeng Sun, Lanxiang Hu, Yu-Yang Qian, Jiaqi Leng, et al. · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22426)]  
  Cross-trajectory latent injection for Parallel Looped Transformers through lightweight attention residuals. At eight loops it reduces perplexity by 3.4-17.1% relative to vanilla PLTs and by 10.5-37.3% relative to the non-looped baseline, with 0.3% extra decoding time over vanilla PLTs.

- **[Running a 9.4B looped transformer on an 8GB laptop GPU: NF4 + int8 KV + MTP speculative decoding](https://github.com/ZeningXiong/loop_transformer)**  
  ZeningXiong · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/ZeningXiong/loop_transformer)] ![GitHub stars](https://img.shields.io/github/stars/ZeningXiong/loop_transformer?style=social)  
  Inference stack for SenseNova-Loop-9B-Preview on an RTX 4070 Laptop (8 GB), combining NF4 weights, quantized KV, CUDA graphs and MTP self-speculative decoding. Reports 20.2 tok/s at 16K context versus 1.6-1.8 tok/s at the start, 5.4 GB model memory, and KL 0.146 for full NF4.

- **[LoopFill: Pipelined Multi-Token Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2611.19649)**  
  Siqi Zhu, Suozhi Huang, Yi Zhao, Jiaxuan You · *Preprint* · 2026-11-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.19649)]  
  Training-free speculative decoding combining multi-token suffix drafts with shallow-loop predictions in a single draft tree. Across seven benchmarks, average speedup over greedy decoding is 5.85x on Ouro-2.6B and 5.13x on Huginn-3.5B.

- **[Architectures and KV Replay for Depth-Recurrent Language Models](https://arxiv.org/abs/2611.19446)**  
  Lucia Licakova, Niklas Schmidinger, Lukas Hauzenberger, Sebastian Böck, et al. · *NeurIPS 2026 LIGHT Workshop* · 2026-11-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.19446)]  
  Studies memory growth of KV states across recurrence iterations. Covers a looped hybrid with mLSTM or Gated DeltaNet replacing most attention, a Parcae-style recurrent workspace, and recurrent KV replay where only selected iterations write KV states that later iterations reuse, retaining performance close to full looped Transformers.

- **[Looping Deeper Without Growing the KV Cache: Recurrent Depth for Causal Encoder-Decoders](https://arxiv.org/abs/2611.13378)**  
  Jiaqi Leng, Minshen Zhang, Zhaofeng Sun, Yu-Yang Qian, et al. · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.13378)]  
  Looped causal encoder-decoder with recurrence in the encoder and last-round KV sharing via fixed-point training. Recovers 86-93% of a looped Transformer's gain with 1/6 of its global KV; looping DeepSeek-V4.1-Flash for 8 rounds holds 36.8x less KV per token and serves 3.6x higher throughput on 8K-token prompts.

- **[Not All Loops Cost the Same: Phase-Dependent Depth for Serving Looped Transformers](https://arxiv.org/abs/2611.07211)**  
  Zhixu Du, Yuhan Cheng, Hai "Helen" Li, Yiran Chen · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.07211)]  
  LoopDuet is a training-free serving approach selecting separate loop depths for prefilling and decoding, with a vLLM implementation that gathers tokens needing recurrence into compact batches. On HotpotQA, Huginn delivers 19% more throughput than the fastest tested uniform setting meeting the same accuracy criterion.

- **[LooM: Loop-Invariant Memory for Causal Encoder-Decoder Language Models](https://arxiv.org/abs/2611.06835)**  
  Lele Yang, Muxi Diao, Zhonghao Yan, Jiankang Chen, et al. · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.06835)]  
  In a causal encoder-decoder, loops only the decoder layers after the first; each publishes a token's KV entry only on its first visit so the cache does not grow with loop count. One model trained on randomly sampled budgets covers every budget from 3 to 21 layer executions per token without a router.

- **[LoopVQ: Sub 1-bit KV Cache Quantization for Looped Transformers](https://arxiv.org/abs/2611.05304)**  
  Minsoo Cheong, Sungjoo Yoo · *Preprint* · 2026-11-03 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.05304)] [[Code](https://github.com/mscheong01/LoopVQ)] ![GitHub stars](https://img.shields.io/github/stars/mscheong01/LoopVQ?style=social)  
  KV cache vector quantization coding channels of multiple loop steps jointly, with codebook fine-tuning. At 0.5 bits per element it outperforms existing KV vector quantization on Ouro and Huginn; the SGLang implementation raises peak serving throughput by up to 4.3x and 6.1x on Ouro 1.4B and 2.6B.

- **[LoopKV: Loop-Aware KV Cache Compression for Serving Looped Transformers](https://arxiv.org/abs/2611.04137)**  
  Tianle Zhou, Yang Zhang, Tianyu Wu, Zhuohan Wang, et al. · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.04137)]  
  Offline profile picks 4-bit storage, 2-bit storage or reuse of final-loop KV for each (loop, layer) cell, executed by a fused vLLM kernel. On Ouro-1.4B, LoopKV-M stores 35% less KV than KIVI-4 and sustains 1.7-2.2x its goodput under a latency SLO.

- **[CopyLoop: Fast Looped Transformer Decoding via Context Copying and Shallow Screening](https://arxiv.org/abs/2610.38822)**  
  Wenyu Du, Stephen Chung · *Preprint* · 2026-10-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.38822)]  
  Training-free decoding combining context-copy proposals, shallow-depth screening and continuous recurrent scheduling. Across Ouro, Raven and Huginn checkpoints it achieves 2.98x-10.70x speedup over full-depth autoregressive decoding on Base models and 2.74x-3.52x on Thinking models.

- **[heejunkim00/ResidualQuant](https://github.com/heejunkim00/ResidualQuant)**  
  heejunkim00 · *GitHub* · 2026-10-28 · `💻 code / results`  
  [[Code](https://github.com/heejunkim00/ResidualQuant)] ![GitHub stars](https://img.shields.io/github/stars/heejunkim00/ResidualQuant?style=social)  
  Low-bit KV cache quantization for looped transformers. Earlier loops are stored as INT2 residuals relative to an INT4 last-loop anchor, using least-squares scaling and shared rotations. Packed CUDA attention kernels integrate with vLLM's paged cache. Evaluated on Ouro-1.4B, Ouro-2.6B and Huginn-3.5B with GSM8K, MATH500, HumanEval and MBPP.

- **[LoopFold: Parallelizing Recurrent Depth in Looped Transformers](https://arxiv.org/abs/2610.35556)**  
  Feichen Song, Boyi Zeng, Yiqin Hao, Shixiang Song, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.35556)]  
  Folds multiple recurrent depths into parallel batches using a predictor for later-loop inputs and a corrector. In 1.4B experiments, average zero-shot accuracy over eight tasks rises from 53.41% to 56.38% with depth, and decoding latency is 46% lower than a nine-loop vanilla model.

- **[LoopAhead: Speculating Ahead for Faster Decoding in Looped Language Models](https://arxiv.org/abs/2610.21594)**  
  Zixuan Liu, Nan Xue, Rui Bao, Yuhang Xu, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.21594)]  
  Speculative decoding framework with a lightweight lookahead drafter using early-loop states and feedback-guided scheduling of draft branches. Achieves up to 7.82x decoding speedup over autoregressive decoding while preserving the target model's output distribution.

- **[Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers](https://openreview.net/forum?id=kwTFlHbCax)**  
  Wuhan University · *Preprint* · 2026-10-12 · `💻 code / results`  
  [[Paper](https://openreview.net/forum?id=kwTFlHbCax)] [[Code](https://github.com/whucs21Mzy/loopahead)] ![GitHub stars](https://img.shields.io/github/stars/whucs21Mzy/loopahead?style=social)  
  Training-free speculative decoder in SGLang for looped and recurrent transformers. Early-loop predictions extend draft trees, and the full-depth model verifies. Mean decode speedup over native SGLang AR on RTX 3090 is 3.75× on Ouro-1.4B and 4.82× on Ouro-2.6B, up to 7.97× on TinyLlama.

- **[ResidualQuant: KV Cache Quantization for Looped Transformers with 2-Bit Residuals](https://arxiv.org/abs/2610.10381)**  
  Heejun Kim, Junyoung Lee, SangLyul Cho, Dongsu Han, et al. · *Preprint* · 2026-10-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.10381)]  
  Uses final-loop KV states as a reference and low-precision residuals for other loops, with least-square scaling, rotation and loop-wise mixed precision. Reduces theoretical KV storage by 80.7% near BF16 accuracy; on an RTX 5090 improves peak throughput by up to 5.38x.

- **[Decoding Looped Transformers Better for (Almost) Free](https://arxiv.org/abs/2610.02185)**  
  Weihao Liu, Huangjie Zheng, Tianrong Chen, Rohit Dilip, et al. · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.02185)]  
  Training-free contrastive decoding contrasting the final prediction with an earlier recurrent pass. LoopCD-Logits raises Ouro-2.6B-Thinking AIME 2024 pass@1 from 61.88% to 73.33%; halving loops while matching or exceeding full-depth baselines reduces forward FLOPs by 22.5% to 48.2%.

- **[Shallow Queries, Mature Values: Depth-Asynchronous Self-Speculation for Looped Transformers](https://arxiv.org/abs/2609.34538)**  
  Guanghao Li, Zihan Su, Hao Yu, Jinyang Jiang, et al. · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.34538)]  
  DAS decouples the depth of draft computation from the depth of verified-prefix representations it reads, letting shallow queries use full-depth prefix values. DAS-Wave achieves 4.00-6.96x mean throughput speedup over paired full-depth autoregressive decoding across four recurrent-model checkpoints.

- **[Attention Routing Stabilizes Early: Working-Set Inference for Recurrent Language Models](https://arxiv.org/abs/2609.27373)**  
  Ke Wan, Chen Chen · *Preprint* · 2026-09-23 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.27373)] [[Code](https://github.com/tbn5pj/WISE_code)] ![GitHub stars](https://img.shields.io/github/stars/tbn5pj/WISE_code?style=social)  
  Finds attention routing stabilizes earlier than representations across recurrent depth. WISE, training-free, discovers a block-structured working set with global attention early and reuses it later. At 64K context the implementation achieves up to a 6.46x decode throughput improvement under GPU memory pressure.

- **[floatingtrees/loop-infer](https://github.com/floatingtrees/loop-infer)**  
  floatingtrees · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/floatingtrees/loop-infer)] ![GitHub stars](https://img.shields.io/github/stars/floatingtrees/loop-infer?style=social)  
  A Nano-vLLM fork for looped transformers with per-token early exit, returning logprobs and per-token depth for RL. The README reports up to 2.5x faster offline inference than nano vLLM on Ouro-1.4B and about 1% overhead from early-exit bookkeeping.

- **[Superone77/FlashLoop](https://arxiv.org/abs/2609.29812)**  
  Superone77 · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.29812)] [[Code](https://github.com/Superone77/FlashLoop)] ![GitHub stars](https://img.shields.io/github/stars/Superone77/FlashLoop?style=social)  
  Training-free inference framework for looped transformers using token-sparse updates, loop-aware sparse attention and KV-residual quantization. Reports up to 1.64x end-to-end speedup and up to 6x KV-cache memory reduction; includes a pip package and an SGLang integration PR.

- **[LoopSpec: Pipelined Self-Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2609.17184)**  
  SangLyul Cho, Langqing Cui, Sehoon Kim, Dongsu Han, et al. · *Preprint* · 2026-09-15 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.17184)] ![GitHub stars](https://img.shields.io/github/stars/kaist-flexml-lab/loopspec?style=social)  
  Training-free self-speculative decoding drafting from early recurrent states in a pipelined manner, with a selective second proposal from deeper depth and closed-form optimal proposal depths. Achieves up to 6.83x inference speedup across diverse looped transformers on reasoning and coding benchmarks.

- **[kaist-flexml-lab/loopspec](https://github.com/kaist-flexml-lab/loopspec)**  
  kaist-flexml-lab · *GitHub* · 2026-09-11 · `💻 code / results`  
  [[Code](https://github.com/kaist-flexml-lab/loopspec)] ![GitHub stars](https://img.shields.io/github/stars/kaist-flexml-lab/loopspec?style=social)  
  SGLang-based code for LoopSpec, pipelined self-speculative decoding for Ouro and Raven, with an inference server, streaming demo and benchmark scripts. Reports up to 6.83x decoding speedup.

- **[InferMatrixLab/vllm-rlt](https://github.com/InferMatrixLab/vllm-rlt)**  
  InferMatrixLab · *GitHub* · 2026-09-10 · `💻 code / results`  
  [[Code](https://github.com/InferMatrixLab/vllm-rlt)] ![GitHub stars](https://img.shields.io/github/stars/InferMatrixLab/vllm-rlt?style=social)  
  A vLLM-inspired standalone inference and serving engine for looped transformers that schedules individual recurrent loops, so requests at different depths share a batch. Includes wavefront chunked prefill and experimental token-level decode pipelining.

</details>

## 🧪 Surveys and Reading Lists

*Surveys and curated collections of looped-transformer research.*

<details>
<summary><b>3 entries</b></summary>

- **[haiquanlu/awesome-efficient-looped-transformers](https://github.com/haiquanlu/awesome-efficient-looped-transformers)**  
  *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Code](https://github.com/haiquanlu/awesome-efficient-looped-transformers)] ![GitHub stars](https://img.shields.io/github/stars/haiquanlu/awesome-efficient-looped-transformers?style=social)  
  Reading list on making looped transformers cheap to train, store and run. Lists 330 papers, 140 with public code, grouped by topic including adaptive depth, KV cache, speculative decoding, efficient training and retrofitting pretrained models.

- **[Looped Transformers: From Parameter Efficiency to Inference-Time Scaling](https://arxiv.org/abs/2612.21644)**  
  Not stated · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21644)]  
  Examines how architecture and training shape the use of intermediate results in looped transformers across language modeling, computer vision, multimodal reasoning and embodied control. Traces the path from early machine-translation work to recent inference-time scaling studies.

- **[Deep-AI-Alliance-DAA/Looped-Transformers-Hands-On](https://github.com/Deep-AI-Alliance-DAA/Looped-Transformers-Hands-On)**  
  *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/Deep-AI-Alliance-DAA/Looped-Transformers-Hands-On)] ![GitHub stars](https://img.shields.io/github/stars/Deep-AI-Alliance-DAA/Looped-Transformers-Hands-On?style=social)  
  Tutorial on looped transformers with code. Trains a tiny looped model in PyTorch and MLX (each run under half a minute), then runs Inkling at 1 to 5 passes on an RTX 5090, L20, GB10 and a Mac. Available in English and three Chinese variants.

</details>

## 📚 Foundations and Related Fields

*Earlier work the field builds on.*

<details>
<summary><b>6 entries</b></summary>

- **[Looped Transformers: When Does Recurrence Pay Off?](https://arxiv.org/abs/2611.35712)**  
  Minh Le, Truong Giang Doan, Bao-Ngoc Dao, Minh Chu Xuan, et al. · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.35712)]  
  Unified analysis of looped Transformers for language modeling and NLP along architecture, training and inference axes, synthesizing theoretical and empirical evidence and proposing a framework for choosing looped models under application-specific constraints, illustrated with two deployment scenarios. 39 pages.

- **[lobehub/awesome-loop-transformer](https://github.com/lobehub/awesome-loop-transformer)**  
  LobeHub · *GitHub* · 2026-11-26 · `💻 code / results`  
  [[Code](https://github.com/lobehub/awesome-loop-transformer)] ![GitHub stars](https://img.shields.io/github/stars/lobehub/awesome-loop-transformer?style=social)  
  Guide to looped Transformers and related language-model loops with annotated papers, architecture diagrams, model weights and technical reports: 85 looped-transformer papers, 31 on related loops and 52 model entries with downloadable weights.

- **[Interactive-Active-AI/Aha-Looped-Transformer](https://github.com/Interactive-Active-AI/Aha-Looped-Transformer)**  
  Interactive-Active-AI · *GitHub* · 2026-09-15 · `💻 code / results`  
  [[Code](https://github.com/Interactive-Active-AI/Aha-Looped-Transformer)] ![GitHub stars](https://img.shields.io/github/stars/Interactive-Active-AI/Aha-Looped-Transformer?style=social)  
  An open visual atlas of 199 curated works on looped transformers, recurrent computation, adaptive depth and latent reasoning, with a website and per-paper pages generated from data files.

- **[asimfish/awesome_loop_transformer](https://github.com/asimfish/awesome_loop_transformer)**  
  asimfish · *GitHub* · 2026-09-06 · `💻 code / results`  
  [[Code](https://github.com/asimfish/awesome_loop_transformer)] ![GitHub stars](https://img.shields.io/github/stars/asimfish/awesome_loop_transformer?style=social)  
  Catalog of 333 papers on looped transformers, recurrent depth and latent reasoning with English reading guides, diagrams, a searchable browser, topic index and machine-readable CSV.

- **[HJSang/awesome-looped-transformers](https://github.com/HJSang/awesome-looped-transformers)**  
  HJSang · *GitHub* · 2026-09-04 · `💻 code / results`  
  [[Code](https://github.com/HJSang/awesome-looped-transformers)] ![GitHub stars](https://img.shields.io/github/stars/HJSang/awesome-looped-transformers?style=social)  
  Awesome list of papers, code, models and blogs on looped, recurrent-depth and weight-tied Transformers, organized into categories such as theory, pretrained looped LMs, adaptive depth and retrofitting, annotated by loop topology and depth control.

- **[Mrkkew/Awesome-Loop-Transformers](https://github.com/Mrkkew/Awesome-Loop-Transformers)**  
  Mrkkew · *GitHub* · 2026-09-04 · `💻 code / results`  
  [[Code](https://github.com/Mrkkew/Awesome-Loop-Transformers)] ![GitHub stars](https://img.shields.io/github/stars/Mrkkew/Awesome-Loop-Transformers?style=social)  
  Bilingual English/Chinese catalog of 300 papers on looped and recursive Transformers, latent reasoning and test-time compute, with official code links and summaries.

</details>

## Legend

`📄 peer-reviewed` · `📝 preprint` · `💻 code / results` · `💬 post only`

Click a section's list to open it. Entries are newest first within each section, except historical sections, which read oldest first. Summaries report the source's own numbers and settings. Evidence labels say what kind of source backs an entry, not whether its claims hold. Citation counts, where shown, are from Semantic Scholar (S2), OpenAlex (OA) or Crossref (CR) at the time the entry was added; the sources are not comparable, so read them as orders of magnitude.

## How This List Is Maintained

An automated sweep (daily) checks arXiv, GitHub and the Hugging Face Hub for new work. Entries need to be about looped transformers or direct groundwork for it. On-topic papers are listed whatever their traction; repositories are listed once they show traction or come from an organization, and young ones are kept on a watch list and re-checked. Categories grow as the field does: a new section opens when work no longer fits the existing ones. Corrections are welcome as issues or pull requests.

## Related Lists

- [ngocdaobao/Awesome-Looped-Transformers](https://github.com/ngocdaobao/Awesome-Looped-Transformers): 121 stars
- [HJSang/awesome-looped-transformers](https://github.com/HJSang/awesome-looped-transformers): 12 stars
- [shreshthsaini/awesome-looped-transformers](https://github.com/shreshthsaini/awesome-looped-transformers): 2 stars

## Contributing

Contributions are welcome. To add a work, open a pull request that adds one object to [`data/entries.json`](data/entries.json) in the same style as the existing entries, then run `python3 scripts/build.py`. Each pull request is reviewed, and it is merged once its relevance is confirmed. **If you are an author of the work, say so** in the pull request and include the details: affiliation, status (preprint, under review or accepted, and where), links to code and data, and the headline result with its setting. See [CONTRIBUTING.md](CONTRIBUTING.md) for the fields and inclusion rules.

## Citation

```bibtex
@misc{awesome-looped-transformers,
  author       = {Pakdamansavoji, Sajjad},
  title        = {Awesome Looped Transformers},
  year         = {2026},
  howpublished = {\url{https://github.com/SajjadPSavoji/awesome-looped-transformers}}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SajjadPSavoji/awesome-looped-transformers&type=Date)](https://star-history.com/#SajjadPSavoji/awesome-looped-transformers&Date)
