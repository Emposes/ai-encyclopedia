# Proposal stub: Conformal Prediction & Distribution-Free Uncertainty (ml/20)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
Conformal prediction wraps any trained model and returns a prediction set or
interval with a finite-sample coverage guarantee, assuming only that
calibration and test points are exchangeable. It costs one held-out split and
a quantile. That makes it the cheapest honest uncertainty method available,
and it is now applied to LLM outputs, judges and agents. The guarantee is
marginal, not per-input, and it breaks under distribution shift, which is
where most current research sits. `content.json` covers calibration
(evaluation/02) and prediction intervals for forecasts (timeseries/06) and has
no mention of conformal methods.

## Proposed outline
1. What a coverage guarantee is, and what calibration does not give you
2. Split conformal: nonconformity scores, the calibration quantile, the proof in five lines
3. Regression: conformalized quantile regression; classification: adaptive prediction sets
4. Marginal versus conditional coverage: what is impossible, and group-conditional workarounds
5. Beyond exchangeability: covariate-shift weighting, adaptive conformal inference for time series, anytime-valid variants
6. Conformal risk control: bounding any monotone loss, not just miscoverage
7. Conformal methods for LLMs: multiple-choice sets, semantic-entropy scores, abstention, LLM-as-judge intervals, and where the guarantee is weaker than it looks
8. References

Links: stats/04 (inference), evaluation/02 (calibration), timeseries/06
(prediction intervals), quant/06 (VaR backtesting as a coverage test),
issue #16 (LLM evaluation).

## Key references
Foundations (peer-reviewed):
- Vovk, Gammerman, Shafer, "Algorithmic Learning in a Random World", Springer 2005
- Romano, Patterson, Candès, "Conformalized Quantile Regression", NeurIPS 2019
- Tibshirani, Barber, Candès, Ramdas, "Conformal Prediction Under Covariate Shift", NeurIPS 2019
- Gibbs & Candès, "Adaptive Conformal Inference Under Distribution Shift", NeurIPS 2021
- Barber, Candès, Ramdas, Tibshirani, "Conformal prediction beyond exchangeability", Annals of Statistics 51(2), 2023
- Angelopoulos, Bates, Fisch, Lei, Schuster, "Conformal Risk Control", ICLR 2024; arXiv 2208.02814
- Angelopoulos & Bates, "A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification"; arXiv 2107.07511

LLM applications:
- Kumar et al., "Conformal Prediction with Large Language Models for Multi-Choice Question Answering"; arXiv 2305.18404
- "Uncertainty-aware large language models: a scoping review of conformal prediction methods", Phil. Trans. R. Soc. A, 2026; doi 10.1098/rsta.2026.0061
- "LLMs Uncertainty Quantification via Adaptive Conformal Semantic Entropy", IJCAI 2026 (proceedings paper 711)

Recent, seen as titles or snippets only (verify before citing):
- Anytime-Valid Conformal Risk Control; arXiv 2602.04364
- Anytime Valid Conformal Prediction on Streaming Time Series; arXiv 2611.20905
- Robust Conformal Consensus (LLM-as-judge intervals); arXiv 2609.06367
- Conformity Breaks Conformal Prediction; arXiv 2609.04445

## Scoring
- Relevance: high. Touches the ml, evaluation, timeseries and quant tracks.
- Durability: high. Sections 1-6 rest on two decades of peer-reviewed theory.
  Medium for section 7, where methods are recent and the exchangeability
  assumption is often not met.

## Caveats
This is a gap fill prompted by 2026 activity (a journal scoping review, an
IJCAI paper, anytime-valid preprints), not a single new result. arXiv was
unreachable from the session; recent items were not read in full.
