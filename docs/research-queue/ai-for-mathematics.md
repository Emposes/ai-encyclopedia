# Proposal stub: AI for Mathematics: Formal Proof, Autoformalization & Program Search (chapters/20)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
Mathematics is the one domain where a model's output can be checked by a
small trusted program instead of by a judge, a benchmark or a human. A proof
assistant such as Lean either accepts a proof or rejects it, which turns
theorem proving into a search problem with a perfect verifier and makes
hallucination irrelevant to correctness. Two lines of work exploit this:
proof search in a formal system (GPT-f, AlphaProof) and evolutionary program
search scored by an evaluator (FunSearch, AlphaEvolve). The hard part has
moved from finding proofs to stating the right theorem: a machine-checked
proof certifies the formal statement, not the informal claim it is meant to
capture. `content.json` has no chapter or section on theorem proving,
autoformalization or proof assistants.

## Proposed outline
1. Why maths is different: a verifier you can trust, and what it does not verify
2. Proof assistants in ten minutes: Lean 4, tactics, the kernel, mathlib
3. Proof search as RL: GPT-f, expert iteration, AlphaProof's AlphaZero loop and test-time RL
4. Autoformalization: translating informal maths to formal statements, and the faithfulness problem
5. The neuro-symbolic route: AlphaGeometry's language model plus deduction engine
6. Program search for constructions: AlphaTensor, FunSearch, AlphaEvolve
7. Benchmarks and their saturation: miniF2F, PutnamBench, formal IMO sets
8. Reading a claimed AI result: what is formalized, in which model, checked by whom. Case study: the 2026 matrix-multiplication exponent preprints
9. References

Links: rl/05 (deep RL, AlphaZero), rl/06 (RL meets LLMs), chapters/12
(inference-time scaling, test-time training), agents/06 (evals), issue #16
(LLM evaluation), issue #22 (AI for science; that proposal covers physical
sciences and has no mathematics section).

## Key references
Peer-reviewed anchors:
- Hubert et al., "Olympiad-level formal mathematical reasoning with reinforcement learning" (AlphaProof), Nature, 2025; doi 10.1038/s41586-025-09833-y
- Trinh et al., "Solving olympiad geometry without human demonstrations" (AlphaGeometry), Nature 625, 2024; doi 10.1038/s41586-023-06747-5
- Fawzi et al., "Discovering faster matrix multiplication algorithms with reinforcement learning" (AlphaTensor), Nature 610, 2022; doi 10.1038/s41586-022-05172-4
- Romera-Paredes et al., "Mathematical discoveries from program search with large language models" (FunSearch), Nature 625, 2024; doi 10.1038/s41586-023-06924-6
- de Moura & Ullrich, "The Lean 4 Theorem Prover and Programming Language", CADE 2021
- Zheng, Han, Polu, "miniF2F: a cross-system benchmark for formal Olympiad-level mathematics", ICLR 2022; arXiv 2109.00110
- Wu et al., "Autoformalization with Large Language Models", NeurIPS 2022; arXiv 2205.12615
- Jiang et al., "Draft, Sketch, and Prove", ICLR 2023; arXiv 2210.12283
- Tsoukalas et al., "PutnamBench", NeurIPS 2024 Datasets & Benchmarks; arXiv 2407.11214

Preprints:
- Polu & Sutskever, "Generative Language Modeling for Automated Theorem Proving" (GPT-f); arXiv 2009.03393
- Novikov et al., "AlphaEvolve: A coding agent for scientific and algorithmic discovery"; arXiv 2506.13131

Case-study material, unreviewed (seen as search snippets only; verify before citing):
- OpenAI, "The matrix multiplication exponent is nine fourths", preprint dated 24 Nov 2026, github.com/openai/math. Claims omega = 9/4 over every field. The accompanying Lean development is reported to cover a narrower model (division-free circuits) than the paper's main theorem.
- Earlier OpenAI preprint (Oct 2026) claiming the upper bound omega <= 9/4 over the complex numbers.
- Third-party expositions of the upper bound: arXiv 2611.04175 (Li, semidirect sums of tensors), arXiv 2611.09716 (Doğan, Lysikov, Sakabe, Walter, tensor value), arXiv 2610.28627 (polynomial packings).

## Scoring
- Relevance: high. It joins the RL, inference-time-compute and evaluation
  material already in the encyclopedia, and is the cleanest worked example of
  search plus a verifier.
- Durability: high for sections 1-7 (four Nature papers, a stable toolchain).
  Low for the section 8 case study as fact: the claim is weeks old and
  unreviewed. It is proposed as an exercise in reading such claims, and the
  section should be rewritten once experts have ruled on it.

## Caveats
Trigger: the 24 Nov 2026 OpenAI preprint and its Hacker News thread
(reported at about 1,000 points by aggregator digests). A matching lower
bound on omega would be an extraordinary result; no named expert assessment
was found. arXiv, GitHub and Hacker News were unreachable from the session,
so the preprints were not read. AlphaProof's DOI and benchmark table were
confirmed from nature.com search results; the other peer-reviewed references
are cited from the published record and should be checked before authoring.
