# Proposal stub: Time Series Foundation Models (timeseries/07)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
A forecasting model can now be pretrained once on a large corpus of real and
synthetic series and applied zero-shot to a series it has never seen. On
aggregate benchmarks the best of these match or beat tuned per-series
statistical models. The claim is contested: benchmark data often overlaps the
pretraining corpora, baselines are often weak, and aggregate scores hide
failures at regime changes. The chapter should teach both the method and the
evaluation argument. `timeseries/06` stops at Prophet, DeepAR and TFT, and
`content.json` has no mention of Chronos, TimesFM or any pretrained forecaster.

## Proposed outline
1. From one model per series to one model for all series: global models, then pretraining
2. Turning a series into tokens: scaling and quantization (Chronos), patching (TimesFM, Moirai), frequency handling
3. Architectures: encoder-decoder, decoder-only, masked encoder, xLSTM; point versus quantile and sample heads
4. Pretraining data: real corpora, synthetic generators (KernelSynth-style), augmentation
5. Beyond univariate: covariates, multivariate and cross-series attention (Chronos-2, Moirai)
6. Evaluation: GIFT-Eval, fev-bench, MASE and CRPS, and why leaderboards mislead (training/test overlap, indirect temporal leakage, weak baselines, regime shifts)
7. When to use one: cold start and many short series versus a tuned ETS/ARIMA; cost, latency, licences
8. References

Links: timeseries/06 (walk-forward, MASE, prediction intervals), chapters/04
(pre-training), issue #31 (tabular foundation models; TabPFN-TS sits on the boundary).

## Key references
Foundations (peer-reviewed):
- Ansari et al., "Chronos: Learning the Language of Time Series", TMLR 2024; arXiv 2403.07815
- Das et al., "A decoder-only foundation model for time-series forecasting" (TimesFM), ICML 2024; arXiv 2310.10688
- Woo et al., "Unified Training of Universal Time Series Forecasting Transformers" (Moirai), ICML 2024; arXiv 2402.02592
- Aksu et al., "GIFT-Eval: A Benchmark for General Time Series Forecasting Model Evaluation"; arXiv 2410.10393

Second generation (preprints):
- Chronos-2: From Univariate to Universal Forecasting; arXiv 2510.15821
- Moirai 2.0: When Less Is More for Time Series Forecasting; arXiv 2511.11698
- fev-bench: A Realistic Benchmark for Time Series Forecasting; arXiv 2509.26468
- From Tables to Time: Extending TabPFN-v2 to Time Series Forecasting; arXiv 2501.02945
- TiRex (xLSTM-based); arXiv ID not confirmed in this sweep

Evaluation critiques:
- Rethinking Evaluation in the Era of Time Series Foundation Models: (Un)known Information Leakage Challenges; arXiv 2510.13654
- TSFMAudit: Data Contamination Auditing in Forecasting Time Series Foundation Models; arXiv 2605.26161
- Hyndman, "Evaluating time series foundation model claims", Hyndsight blog (fpp.robjhyndman.com/hyndsight/foundation_models.html)

Recent, seen as titles or snippets only (verify before citing):
- Tabby: An Open Pretraining Recipe for Time Series Foundation Models; arXiv 2609.13956
- A Unified Scaling Law for Time Series Foundation Models; arXiv 2610.05269
- GIFT-Eval-CTX: A Benchmark for Contextual Forecasting Model Evaluation; arXiv 2610.17794
- Investigating the effects of the patch size in Time Series Foundation Models; arXiv 2611.02750
- Timestral (Mistral), t0 (The Forecasting Company), Morpheus-2.0 (JPMorganChase): known only from a Towards Data Science comparison (7 Nov 2026) and a ResearchGate listing

## Scoring
- Relevance: high. The timeseries track ends in 2019-era deep forecasters.
- Durability: high for sections 1-4 and 6. Four peer-reviewed anchors from 2024,
  two standing benchmarks, and a third wave of entrants in 2026. Medium for
  specific 2026 leaderboard positions, which should not be quoted as settled.

## Caveats
arXiv was unreachable from the session. IDs and claims come from search
results, not from the PDFs. Leaderboard numbers for 2026 models are
self-reported or from secondary write-ups, and one model (Tabby) is classed as
zero-shot by its authors and as fine-tuned by the benchmark.
