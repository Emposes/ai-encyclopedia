# Proposal stub: Recommender Systems: From Two Towers to Generative Retrieval (ml/21)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
A production recommender is a funnel: retrieve a few thousand candidates
from a catalog of millions, rank them with a heavier model, then re-rank
for diversity and business rules. For a decade the retrieval stage has been
two embedding towers and a nearest-neighbour index. Generative retrieval
replaces the index with a sequence model. Each item is assigned a short
code of discrete tokens (a semantic ID, usually from residual quantization
of a content embedding) and a transformer generates the next item's code
token by token. Since 2025 several large platforms have reported online
gains from systems of this kind, and Kuaishou's OneRec reports collapsing
retrieval and ranking into one model. The open questions are how to build
the codes, how to handle a catalog that changes daily, and whether offline
gains hold up; a September 2026 reproducibility study finds no semantic-ID
design that wins across datasets. `content.json` covers recommenders only
as one section of ml/13 (latent factors from matrix factorization).

## Proposed outline
1. The problem: implicit feedback, the retrieve-rank-rerank funnel, why the catalog size dictates the architecture
2. Collaborative filtering recap: matrix factorization and BPR (short; point to ml/13)
3. Two-tower retrieval: in-batch negatives, sampling-bias correction, approximate nearest neighbours
4. Ranking models: feature crosses, wide-and-deep, multi-task objectives
5. Sequential recommendation: self-attention over the interaction history (SASRec)
6. Semantic IDs: residual quantization, codebook collapse and utilization, collisions
7. Generative retrieval: TIGER, constrained beam search, cold-start items
8. Scaling up and unifying the funnel: HSTU, OneRec, RL-style preference alignment
9. Evaluation: offline metrics, sampled-metric pitfalls, the weak-baseline problem, why only online A/B tests settle it
10. Feedback loops: popularity bias, exposure bias, the logged-data problem
11. References

Links: ml/13 (matrix factorization), ml/11 (distance and similarity),
chapters/02 and chapters/03 (transformer, attention), dl/05 (autoencoders
and VAEs, for quantization), agents/07 (RAG, dense retrieval and ANN
indexes), mlops metrics chapters (ranking metrics), issue #20 (causal ML,
for the logged-data problem).

## Key references
Peer-reviewed anchors:
- Koren, Bell, Volinsky, "Matrix Factorization Techniques for Recommender Systems", IEEE Computer 42(8), 2009
- Rendle, Freudenthaler, Gantner, Schmidt-Thieme, "BPR: Bayesian Personalized Ranking from Implicit Feedback", UAI 2009
- Covington, Adams, Sargin, "Deep Neural Networks for YouTube Recommendations", RecSys 2016
- Kang, McAuley, "Self-Attentive Sequential Recommendation", ICDM 2018
- Yi et al., "Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations", RecSys 2019
- Ferrari Dacrema, Cremonesi, Jannach, "Are We Really Making Much Progress? A Worrying Analysis of Recent Neural Recommendation Approaches", RecSys 2019
- Lee, Kim, Kim, Cho, Han, "Autoregressive Image Generation using Residual Quantization", CVPR 2022 (the RQ-VAE used for semantic IDs)
- Rajput et al., "Recommender Systems with Generative Retrieval" (TIGER), NeurIPS 2023, arXiv 2305.05065
- Zhai et al., "Actions Speak Louder than Words: Trillion-Parameter Sequential Transducers for Generative Recommendations" (HSTU), ICML 2024, arXiv 2402.17152

Preprints and industry reports (company-reported online numbers, not independently checked):
- Deng et al., "OneRec: Unifying Retrieve and Rank with Generative Recommender and Iterative Preference Alignment", arXiv 2502.18965 (reports +1.6% watch time on Kuaishou's main feed)
- "OneRec Technical Report", arXiv 2506.13695 (reports serving about 25% of queries; figures differ from the first paper and should not be merged)
- "Generative Recommendation with Semantic IDs: A Practitioner's Handbook" (GRID, Snap), arXiv 2507.22224
- Chen, Fu, Zhao, Zhao, Ren, "What Makes a Good Semantic ID for Generative Recommendation? A Reproducibility Study", arXiv 2609.24430 (21 Sep 2026)

Recent, seen as titles or snippets only (verify before citing):
- "Understanding Semantic IDs: From Item Representation to Item Selection in Generative Recommendation", arXiv 2607.24995
- "Difficulty-Aware Semantic-ID Optimization for Generative Recommendation", arXiv 2608.20611
- A KDD 2026 paper from McAuley's group comparing semantic-ID and item-ID models on memorization and generalization (title not confirmed)
- "A Modular Survey for Semantic ID-Based Generative Recommendation", Preprints.org 202605.0619 (not peer reviewed)
- "Generative Recommendation in Dynamic Catalogs", Preprints.org 202609.1676 (not peer reviewed)

## Scoring
- Relevance: high. Recommenders are among the most widely deployed ML
  systems and the ml track gives them one section. The generative half
  reuses the transformer chapters directly.
- Durability: high for sections 1 to 5, 9 and 10. Medium for 6 to 8: the
  direction has two years of industrial deployment reports behind it, but
  the design choices are unsettled and the headline numbers are
  self-reported.

## Caveats
Gap fill prompted by a run of 2026 work (a reproducibility study, a KDD
paper, two surveys, an industry roundup seen second-hand), not by a single
result. Sources were reached through web search only; no paper was read in
full this run. Venue and year for the older references are from the
published record as recalled and should be checked before authoring. The
TIGER venue was not confirmed by search this run.
