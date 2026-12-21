# Proposal stub: Optimal Execution & Market Impact (quant/13)

Status: proposal only. Not authored. Needs a human go-ahead, then the normal
`author-wave.workflow.mjs` fleet and build gate.

## Thesis
The quant track prices derivatives and measures risk, but says nothing about the
cost of actually trading. Optimal execution is the problem of working a large
order over time when your own trades move the price. It has a clean classical
core (Bertsimas and Lo, Almgren and Chriss), a well-measured empirical law (the
square-root impact law), and twenty years of reinforcement learning work that
uses the closed-form solutions as a benchmark. That last point is what makes it
a good teaching chapter: it is one of the few RL-in-finance settings where the
optimal answer is known, so a reader can see how close a learned policy gets
and why it fails. A 2024 to 2026 line of work adds a second reason: independent
RL execution agents sharing a market learn supra-competitive, collusion-like
schedules, which connects the chapter to the game-theory track. `content.json`
has no chapter on execution, market impact, or implementation shortfall, and
none of the open proposals covers it (#30 is market making, the other side of
the book).

## Proposed outline
1. The problem: implementation shortfall, arrival price, and why a large order
   cannot be sent at once
2. Market impact: temporary and permanent components, the square-root law, and
   how impact is estimated from data
3. Almgren-Chriss: the mean-variance trade-off, the closed-form schedule, the
   efficient frontier of execution, TWAP and VWAP as special cases
4. Beyond linear impact: transient impact and resilience (Obizhaeva-Wang),
   no-dynamic-arbitrage constraints on impact kernels (Gatheral)
5. Execution as an MDP: state, action, reward; Nevmyvaka-Feng-Kearns on real
   order-book data; deep Q-learning and policy-gradient variants
6. What RL adds and what it does not: matching the analytical optimum under a
   correct model, gains under misspecification (regimes, fractional price
   dynamics), and the simulator problem (historical replay has no impact)
7. Multi-agent execution: the liquidation game, Nash against Pareto schedules,
   and learned tacit collusion between independent agents
8. Practice: benchmarks, transaction cost analysis, and what a backtest of an
   execution algorithm can and cannot show

Interactive candidates: an Almgren-Chriss trajectory explorer (risk aversion
slider against schedule shape and the cost-variance frontier); a two-agent
liquidation game showing Nash and Pareto schedules.

Links: quant/01 (stochastic processes), quant/05 (Monte Carlo), rl/03 to rl/05
(value methods, policy gradients, deep RL), game-theory/01 and /02 (equilibria,
repeated games), proposal #30 (market making and LOB modelling), proposal #35
(backtest overfitting).

## Key references
Peer-reviewed anchors:
- Bertsimas, Lo, "Optimal control of execution costs", Journal of Financial
  Markets 1(1), 1998
- Almgren, Chriss, "Optimal execution of portfolio transactions", Journal of
  Risk 3(2), 2001
- Almgren, Thum, Hauptmann, Li, "Direct estimation of equity market impact",
  Risk, 2005
- Nevmyvaka, Feng, Kearns, "Reinforcement learning for optimized trade
  execution", ICML 2006
- Gatheral, "No-dynamic-arbitrage and market impact", Quantitative Finance
  10(7), 2010
- Tóth et al., "Anomalous price impact and the critical nature of liquidity in
  financial markets", Physical Review X 1, 021006, 2011
- Obizhaeva, Wang, "Optimal trading strategy and supply/demand dynamics",
  Journal of Financial Markets 16(1), 2013
- Cartea, Jaimungal, Penalva, "Algorithmic and High-Frequency Trading",
  Cambridge University Press, 2015
- Ning, Lin, Jaimungal, "Double deep Q-learning for optimal execution", Applied
  Mathematical Finance 28(4), 2021
- Lillo, Macrì, "Deep reinforcement learning for optimal trade execution: tacit
  collusion" line, arXiv 2408.11773, reported as published in Annals of
  Operations Research (confirm exact title and volume)

Preprints and recent work (verify before citing):
- Hendricks, Wilcox, "A reinforcement learning extension to the Almgren-Chriss
  model for optimal trade execution", arXiv 1403.2229
- Koulouris, Campajola, "Memory-Induced Supra-Competitive Outcomes Between Deep
  Reinforcement Learning Agents in Optimal Trade Execution", arXiv 2605.20348
- Koulouris, Campajola, "Beyond Supra-Competitive Outcomes: Collusive Behaviour
  in Deep Reinforcement Learning for Optimal Execution Games", arXiv 2610.00619
- Garcin, Pu, Verrier, "Optimal execution in a fractional setting with
  reinforcement learning", arXiv 2611.11373 (Nov 2026)
- "ABIDES-MARL: A Multi-Agent Reinforcement Learning Environment for Optimal
  Execution with Endogenous Liquidity", arXiv 2511.02016
- An entropy-regularised actor-critic method for mean-quadratic-variation
  execution, Finance and Stochastics 30:597-655, 2026 (title and authors not
  confirmed; seen through a search snippet only)

## Scoring
- Relevance: high. It fills the largest remaining hole in the quant track and
  joins three existing tracks (quant, rl, game-theory).
- Durability: high for sections 1 to 5, which rest on 1998 to 2013 literature
  that is standard in every execution desk and textbook. Medium for section 7,
  where the collusion results are recent, simulation-only, and from a small
  number of groups.

## Caveats
arxiv.org was not reachable from this session, so every 2026 item above was
seen through search results, not the abstract page. IDs, authors and titles are
consistent across snippets but should be opened before they are cited. A
single-author December 2026 working paper on regime-aware Almgren-Chriss
(GitHub only) was seen and left out as unreviewed.
