# Proposal stub: RL at scale: when on-policy training goes off-policy (expand rl/06)

Status: proposal. Not authored. Waiting on a human go-ahead.

## Thesis
LLM RL pipelines generate rollouts with one engine (vLLM, SGLang) and compute gradients with another (FSDP, Megatron). At identical weights the two engines give different token probabilities: different kernels, reduction orders, and often a different precision (FP8 or BF16 rollouts, BF16 training). The result is that a nominally on-policy algorithm such as PPO or GRPO is trained on samples from a slightly different behaviour policy. This is the textbook off-policy problem from rl/04 and rl/05, showing up as a systems bug. Since mid-2025 several groups report it as a cause of reward collapse in long runs. The proposed fixes are truncated importance sampling on the engine ratio, rejection or masking of high-mismatch tokens, FP16 instead of BF16, and learning-rate scheduling. rl/06 now stops at GRPO and RLVR and says nothing about the systems layer, where most RL failures in practice come from.

## Proposed outline (one new section in rl/06, about 1,200 words)
1. The two-engine pipeline: why rollout and training are separate, and what asynchrony and quantized rollouts buy
2. Same weights, different probabilities: where the mismatch comes from (kernels, precision, MoE routing, sampler settings)
3. Back to rl/04: behaviour policy and target policy, the importance ratio, variance
4. Corrections: truncated importance sampling (bias for bounded variance), token masking and rejection, precision choices
5. Diagnostics: tracking the per-token KL between the two engines, and spotting collapse early
6. Short note: domain-sequential (cascade) RL as a curriculum choice, versus joint multi-domain RL

Links: rl/04 (policy gradients, importance sampling), rl/05 (PPO clipping), rl/06 (GRPO/RLVR), chapters/07 (quantization), chapters/08 (inference engines).

## Key references
Peer-reviewed anchors:
- Precup, Sutton, Singh, "Eligibility Traces for Off-Policy Policy Evaluation", ICML 2000 (importance sampling in RL)
- Schulman et al., "Proximal Policy Optimization Algorithms", arXiv 1707.06347 (2017)
- Espeholt et al., "IMPALA: Scalable Distributed Deep-RL with Importance Weighted Actor-Learner Architectures", ICML 2018 (V-trace, truncated IS when actors lag the learner; the closest earlier relative of this problem)
- "On the Rollout-Training Mismatch in Modern RL Systems", NeurIPS 2025 (truncated IS fix; author list not confirmed this run)
- Nemotron-Cascade, "Scaling Cascaded Reinforcement Learning for General-Purpose Reasoning Models", arXiv 2512.13607; NeurIPS 2026 oral (an award is reported second-hand, not confirmed)

Preprints:
- "Your Efficient RL Framework Secretly Brings You Off-Policy RL Training", 2025 blog/tech report (first author given as Feng in one source and Yao in another; check before citing)
- "Defeating the Training-Inference Mismatch via FP16", arXiv 2510.26788
- "Beyond Precision: Training-Inference Mismatch is an Optimization Problem and Simple LR Scheduling Fixes It", arXiv 2602.01826
- "Diagnosing Training Inference Mismatch in LLM Reinforcement Learning", arXiv 2605.14220 (14 May 2026)
- Adaptive Importance Sampling for FP8 rollouts, arXiv 2605.13907
- "FP8-RL: A Practical and Stable Low-Precision Stack for LLM Reinforcement Learning", arXiv 2601.18150

Seen as titles or snippets only (verify before citing):
- "Rethinking Training-Inference Mismatch in LLM Reinforcement Learning: Where It Arises and How to Correct It", arXiv 2609.32444
- "On the Origin and Evolution of Training-Inference Mismatch in LLM Reinforcement Learning", arXiv 2610.40945
- Survey, Preprints.org 202610.2922 (not peer reviewed)

## Scoring
- Relevance: high. It completes rl/06, and it is the clearest real-world case of the importance sampling theory the rl track already teaches.
- Durability: high for sections 1, 3 and 4, since the off-policy framing does not depend on any one framework. Medium for the specific fixes: FP16 against BF16 and LR scheduling are still contested.

## Caveats
Sources reached through web search only; no paper read in full. The papers disagree on which fix is best, and the section should present that as an open question.
