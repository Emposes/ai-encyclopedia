# Proposal stub: Deep Hedging: Learning to Hedge Under Frictions (quant/11)

Status: proposal, awaiting human go-ahead. Not a chapter.

## Thesis
Black-Scholes delta hedging is exact only in a market with continuous
trading and no costs. With transaction costs, discrete rebalancing or
liquidity limits there is no perfect replication, and hedging becomes an
optimization: choose a trading policy that minimizes a risk measure of the
terminal hedged P&L. Deep hedging parameterizes that policy with a neural
network and trains it by gradient descent through simulated paths. It needs
no closed-form Greeks and treats costs as part of the objective. Its
weakness is that the policy is only as good as the simulator it was trained
on, which is where current work on robustness sits. `content.json` covers
delta hedging in the frictionless setting (quant/02, quant/03) and has no
mention of deep hedging or of hedging under transaction costs.

## Proposed outline
1. Where replication breaks: discrete rebalancing, proportional costs, Leland's adjustment
2. Hedging as optimization: terminal P&L, convex risk measures, entropic risk and CVaR as training losses
3. The deep hedging setup: policy network, simulated paths, differentiating through the P&L
4. What the network learns: recovering delta with zero costs, the no-transaction band with costs
5. Architecture as prior: the no-transaction band network and the Whalley-Wilmott asymptotics
6. Relation to RL: pathwise gradients versus policy gradient and actor-critic; Deep Bellman Hedging
7. Model risk: simulator misspecification, adversarial and distributionally robust training, rough volatility
8. Practice: indifference pricing from the trained hedge, backtesting, what desks report using
9. References

Links: quant/03 (Black-Scholes and the Greeks), quant/05 (Monte Carlo),
quant/06 (risk measures), rl/04 (policy gradients), issue #30 (market
making with RL), issue #32 (generative volatility surfaces, the simulator
side of the same problem).

## Key references
Peer-reviewed anchors:
- Buehler, Gonon, Teichmann, Wood, "Deep hedging", Quantitative Finance 19(8), 1271-1291, 2019; arXiv 1802.03042
- Leland, "Option Pricing and Replication with Transactions Costs", Journal of Finance 40(5), 1985
- Whalley & Wilmott, "An Asymptotic Analysis of an Optimal Hedging Model for Option Pricing with Transaction Costs", Mathematical Finance 7(3), 1997
- Föllmer & Schied, "Convex measures of risk and trading constraints", Finance and Stochastics 6, 2002
- Cao, Chen, Hull, Poulos, "Deep Hedging of Derivatives Using Reinforcement Learning", Journal of Financial Data Science 3(1), 2021
- Horvath, Teichmann, Žurić, "Deep Hedging under Rough Volatility", Risks 9(7), 2021
- "Distributional Adversarial Attacks and Training in Deep Hedging", NeurIPS 2025; arXiv 2508.14757

Preprints:
- Imaki, Imajo, Ito, Minami, Nakagawa, "No-Transaction Band Network: A Neural Network Architecture for Efficient Deep Hedging"; arXiv 2103.01775
- Buehler, Murray, Wood, "Deep Bellman Hedging"; arXiv 2207.00932

Recent, seen as titles or snippets only (verify before citing):
- "Distributional Deep Hedging"; arXiv 2611.26652 (revised Nov 2026; ID from an arXiv listing snippet, not confirmed by a second search)
- "Adversarial Training for Deep Hedging in Nonstationary Markets" (WRAP); arXiv 2610.07162
- "Bridging Stochastic Control and Deep Hedging: Structural Priors for No-Transaction Band Networks"; arXiv 2603.29994
- "Towards a fast and robust deep hedging approach"; arXiv 2504.16436

## Scoring
- Relevance: high. It is the natural sequel to quant/03 and the first place
  the quant and RL tracks meet on a problem with a known classical answer.
- Durability: high for sections 1-6. The 2019 paper is the standard
  reference and the cost-aware theory it connects to dates from 1985-1997.
  Medium for section 7, where robust-training results are recent.

## Caveats
A gap fill prompted by steady 2025-2026 activity (a NeurIPS 2025 paper, at
least three 2026 preprints), not a single new result. arXiv was unreachable
from the session; recent items were not read in full. The classical
references are cited from the published record and should be checked against
the papers before authoring.
