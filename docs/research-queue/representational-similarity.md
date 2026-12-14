# Proposal stub: Comparing representations: CCA, CKA, shape metrics and their limits (expand chapters/13)

Status: proposal. Not authored. Waiting on a human go-ahead.

## Thesis
Mechanistic interpretability (chapters/13) asks what one network computes. A neighbouring and older question asks whether two networks, or two layers, or a network and a brain, compute the same thing. The tools are similarity indices over activation matrices: SVCCA, centred kernel alignment (CKA), representational similarity analysis (RSA) from neuroscience, and Procrustes-based shape metrics that are true distances. They underpin claims readers meet constantly, such as "wider nets learn similar features", "models converge on a Platonic representation" or "layer 12 matches visual cortex". They also have known failure modes: CKA is sensitive to a few high-variance directions, and scores are confounded by depth and width. The NeurIPS 2026 Main Track best paper (metric similarity analysis, arXiv 2603.28764) moves the comparison from activations to the intrinsic Riemannian geometry of the computation, which makes this a good time for a short, careful section. Nothing in `content.json` covers it today.

## Proposed outline (one new section in chapters/13, about 1,000 to 1,500 words)
1. The question: same function, different coordinates. Which invariances a similarity measure should have (rotation, scaling, invertible maps)
2. CCA and SVCCA
3. CKA: linear and kernel forms, HSIC, why invariance to rotation but not to every invertible map
4. RSA and Procrustes shape metrics: similarity scores against true distances
5. Pitfalls: dominance by a few principal directions, depth and width confounds, and why a high score is not functional equivalence
6. Geometry-aware comparison: metric similarity analysis and the spectral ratio on the SPD cone (NeurIPS 2026)
7. Uses: convergence claims (the Platonic Representation Hypothesis and its critique), model-to-brain alignment, checking model merges

Links: chapters/13 (mech interp, SAEs), stats/06 (linear algebra, SVD), ml/10 (kernels), openmodels/06 (model merging), ml/11 (distance and similarity).

## Key references
Peer-reviewed anchors:
- Kriegeskorte, Mur, Bandettini, "Representational Similarity Analysis: Connecting the Branches of Systems Neuroscience", Frontiers in Systems Neuroscience, 2008
- Raghu, Gilmer, Yosinski, Sohl-Dickstein, "SVCCA: Singular Vector Canonical Correlation Analysis for Deep Learning Dynamics and Interpretability", NeurIPS 2017
- Kornblith, Norouzi, Lee, Hinton, "Similarity of Neural Network Representations Revisited", ICML 2019, PMLR 97:3519–3529, arXiv 1905.00414
- Williams, Kunz, Kornblith, Linderman, "Generalized Shape Metrics on Neural Representations", NeurIPS 2021, arXiv 2110.14739
- Huh, Cheung, Wang, Isola, "The Platonic Representation Hypothesis", ICML 2024, PMLR 235, arXiv 2405.07987
- Cayco Gajic, Pellegrino, "Geometry-aware similarity metrics for neural representations on Riemannian and statistical manifolds", arXiv 2603.28764; NeurIPS 2026 Main Track best paper (per the NeurIPS blog, 8 Dec 2026, seen through search results only)

Preprints (verify before citing):
- "Revisiting the Platonic Representation Hypothesis: An Aristotelian View", 2026 (depth and width confounds in CKA; arXiv ID not confirmed)
- "Gauge Freedom and Metric Dependence in Neural Representation Spaces", arXiv 2603.06774
- "A Flow Matching Framework for Neural Representational Dissimilarity", arXiv 2609.31544

## Scoring
- Relevance: medium-high. It fills a gap next to mech interp and gives the reader the tools to judge the convergence and brain-alignment claims they will meet.
- Durability: high for sections 1 to 5, a literature going back to 2008 to 2019. Medium for section 6, which is new, though the best-paper award raises the odds that it lasts.

## Caveats
blog.neurips.cc was not reachable directly. The award list comes from search snippets, which disagreed on the award counts. The MSA attribution is consistent across the snippets, the arXiv listing and the NeurIPS poster page.
