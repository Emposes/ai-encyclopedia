# Proposal stub: Continual Learning — Forgetting, Plasticity & Models That Keep Learning (dl/08 or chapters/21)

Status: proposal only. Not authored. Needs a human go-ahead, then the normal
`author-wave.workflow.mjs` fleet and build gate.

## Thesis
Every model in the encyclopedia is trained once and then frozen. Continual
learning asks what happens when training does not stop: tasks arrive in
sequence, old data is gone, and gradient descent overwrites what the network
knew. The failure has a name (catastrophic forgetting, 1989) and a second,
less known twin (loss of plasticity: networks trained for long enough stop
being able to learn new things at all). The field has a stable taxonomy of
fixes, namely regularisation, replay and architectural isolation, and a
standard set of evaluation scenarios. It became a frontier topic again in 2025
and 2026 because deployed LLM agents are expected to improve from use, and the
live question is where the new knowledge should go: weights, a sparse memory
inside the model, or external context. `openmodels/04` has a short practical
section on forgetting during fine-tuning and `chapters/09` mentions the term.
Neither covers the problem setting, the method families, plasticity loss, or
evaluation. Open proposals #34 (agent memory) and #28 (test-time training)
cover the non-parametric and test-time ends; this chapter would be the
parametric middle and the shared vocabulary for both.

## Proposed outline
1. The setting: non-stationary data, the stability-plasticity dilemma, and why
   i.i.d. training hides the problem
2. Catastrophic forgetting: the original demonstrations, and a worked two-task
   example in weight space
3. Scenarios and metrics: task-, domain- and class-incremental learning;
   average accuracy, forgetting, backward and forward transfer
4. Regularisation methods: EWC and the Fisher information view, synaptic
   intelligence, learning without forgetting (distillation)
5. Replay: experience replay, iCaRL, gradient episodic memory, generative and
   self-synthesised rehearsal
6. Architectural methods: progressive networks, parameter isolation, adapters
   and LoRA per task
7. Loss of plasticity: dormant units, continual backpropagation, why long
   training degrades learning itself
8. Continual learning for LLMs: continual pre-training and fine-tuning,
   knowledge editing, sparse memory fine-tuning, multi-timescale updates
   (nested learning), and the weights-against-context decision
9. Evaluation pitfalls: a replay buffer plus joint training is a hard baseline;
   benchmark sequences are short; pretrained backbones change the picture

Interactive candidates: a two-task loss-landscape widget showing SGD, EWC and
replay trajectories; a forgetting curve over a task sequence with a replay
buffer size slider.

Links: ml/08 (optimisation), stats/04 and stats/05 (Fisher information,
Bayesian view of EWC), rl/05 (experience replay), openmodels/03 and /04
(fine-tuning, forgetting mitigations), chapters/06 (LoRA), proposal #34 (agent
memory), proposal #28 (test-time training), proposal #15 (self-improvement).

## Key references
Peer-reviewed anchors:
- McCloskey, Cohen, "Catastrophic interference in connectionist networks: the
  sequential learning problem", Psychology of Learning and Motivation 24, 1989
- French, "Catastrophic forgetting in connectionist networks", Trends in
  Cognitive Sciences 3(4), 1999
- Li, Hoiem, "Learning without Forgetting", ECCV 2016; TPAMI 40(12), 2018
- Kirkpatrick et al., "Overcoming catastrophic forgetting in neural networks",
  PNAS 114(13), 2017, arXiv 1612.00796
- Zenke, Poole, Ganguli, "Continual learning through synaptic intelligence",
  ICML 2017
- Rebuffi, Kolesnikov, Sperl, Lampert, "iCaRL: Incremental classifier and
  representation learning", CVPR 2017
- Lopez-Paz, Ranzato, "Gradient episodic memory for continual learning",
  NeurIPS 2017
- van de Ven, Tuytelaars, Tolias, "Three types of incremental learning", Nature
  Machine Intelligence 4, 2022
- Dohare et al., "Loss of plasticity in deep continual learning", Nature 632,
  2024
- Wang, Zhang, Su, Zhu, "A comprehensive survey of continual learning: theory,
  method and application", TPAMI 46(8), 2024
- Behrouz, Razaviyayn, Zhong, Mirrokni, "Nested Learning: The Illusion of Deep
  Learning Architectures", NeurIPS 2025

Preprints and recent work (verify before citing):
- Rusu et al., "Progressive neural networks", arXiv 1606.04671
- Lin et al. (Meta FAIR), "Continual Learning via Sparse Memory Finetuning",
  arXiv 2510.15103
- "Improving Sparse Memory Finetuning", arXiv 2604.05248
- "Continual Learning in Large Language Models" (survey), arXiv 2603.12658
- "When Synthetic Data Hurts: On Catastrophic Forgetting in Skill Retrieval for
  LLM Agents", arXiv 2609.10750, reported as accepted to the EMNLP 2026
  Industry track

## Scoring
- Relevance: medium-high. It names a constraint that sits under fine-tuning,
  agents and self-improvement chapters, and gives readers the terms to judge
  "models that learn on the job" claims.
- Durability: high for sections 1 to 7 (1989 to 2024 literature, two Nature
  papers, a TPAMI survey). Medium-low for section 8, which moves quickly and
  where no approach has become standard.

## Caveats
arxiv.org was not reachable from this session; 2026 items were seen through
search results only. A vendor blog post claiming a cheap "learning run" beats
fine-tuning through symbolic world models was seen on Hacker News (9 Dec 2026)
and is not used: single source, no paper.
