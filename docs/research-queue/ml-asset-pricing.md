# Proposal stub: Machine Learning in Asset Pricing: Factors, Characteristics and the Complexity Debate (quant/12)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
Empirical asset pricing asks why some stocks earn higher average returns
than others. The classical answer is a small set of factors (CAPM, then
Fama-French). The machine learning answer, from about 2019, is to predict
returns from hundreds of firm characteristics with trees and neural
networks, or to learn the factors and their loadings jointly. The signal is
weak: a monthly out-of-sample R-squared under one percent is a good result,
and most of it sits in small, illiquid stocks that are expensive to trade.
Since 2024 the field has been arguing over whether heavily
overparameterized models help ("the virtue of complexity") or whether the
reported gains come from something simpler, such as an implicit momentum
rule. The argument is unsettled, and both sides have published. The quant
track is all derivatives pricing and risk; `content.json` has no factor
models, no cross-section of returns and no return prediction.

## Proposed outline
1. The cross-section of returns: CAPM, Fama-French factors, portfolio sorts, Fama-MacBeth regressions
2. The factor zoo: hundreds of published anomalies, multiple testing, what replicates
3. Return prediction as supervised learning: characteristics as features, panel structure, out-of-sample R-squared and why it is tiny
4. What the model comparison showed: Gu-Kelly-Xiu, trees and shallow networks against linear baselines
5. Learning the factors: IPCA, conditional autoencoders, the stochastic discount factor as an adversarial objective
6. Shrinkage and sparsity: ridge and lasso on the SDF, how few factors are needed
7. The complexity debate: random-feature ridge with more parameters than observations, the Nagel critique, the reply, 2026 follow-ups
8. From R-squared to money: transaction costs, small-cap concentration, economic restrictions, decay after publication
9. References

Links: ml/06 (generalization, double descent), ml/13 (matrix
factorization, for PCA-style factors), timeseries/06 (walk-forward
validation), quant/06 (risk measures), issue #33 (portfolio optimization,
the consumer of these forecasts), issue #35 (backtest overfitting; section
2 here should be short and point there).

## Key references
Peer-reviewed anchors:
- Fama, French, "Common risk factors in the returns on stocks and bonds", Journal of Financial Economics 33(1), 1993
- Harvey, Liu, Zhu, "... and the Cross-Section of Expected Returns", Review of Financial Studies 29(1), 2016
- Gu, Kelly, Xiu, "Empirical Asset Pricing via Machine Learning", Review of Financial Studies 33(5), 2020
- Kelly, Pruitt, Su, "Characteristics are covariances: A unified model of risk and return", Journal of Financial Economics 134(3), 2019
- Kozak, Nagel, Santosh, "Shrinking the cross-section", Journal of Financial Economics 135(2), 2020
- Chen, Pelger, Zhu, "Deep Learning in Asset Pricing", Management Science 70(2), 2024
- Avramov, Cheng, Metzker, "Machine Learning vs. Economic Restrictions: Evidence from Stock Return Predictability", Management Science 69(5), 2023
- Jensen, Kelly, Pedersen, "Is There a Replication Crisis in Finance?", Journal of Finance 78(5), 2023
- Kelly, Malamud, Zhou, "The Virtue of Complexity in Return Prediction", Journal of Finance 79(1), 459-503, 2024

Working papers (the debate; not peer reviewed as of this sweep):
- Nagel, "Seemingly Virtuous Complexity in Return Prediction", NBER Working Paper 34104, 2025
- Kelly, Malamud, "Understanding The Virtue of Complexity", SSRN 5346842, 2025 (revised Nov 2025)
- Afsharhajari, Li, "The Virtue of Sparsity in Complexity", arXiv 2604.17166 (v1 Apr 2026; PDF header dated 14 Sep 2026)

Recent, seen as titles or snippets only (verify before citing):
- Kılıç, "Virtue or Mirage? Complexity in Exchange Rate Prediction", Federal Reserve FEDS 2025-089 (revised version; a search summary dates it June 2026)
- "Graph-Informed Deep Factor Model for Statistical Arbitrage", arXiv 2611.34209 (carried over from the 2026-11-30 digest)

## Scoring
- Relevance: high. It is the largest area of quantitative finance the track
  does not touch, and the one where the ml track's material on
  generalization applies most directly.
- Durability: high for sections 1 to 6 and 8, which rest on published work
  from 1993 to 2024. Medium for section 7: the debate is live and should be
  written as a debate, with both positions and no verdict.

## Caveats
Gap fill prompted by the 2025-2026 complexity exchange, not by a single new
result. Sources were reached through web search only; no paper was read in
full this run. Volume and page numbers for the journal references are from
the published record as recalled and should be checked against the papers
before authoring.
