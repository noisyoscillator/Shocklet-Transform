# Institutional Portfolio Risk Management & Capital Allocation: A Mathematical and Operational Monograph

**Subtitle:** Common-Horizon Tail Risk, Joint Market–Liquidity Stress, Global Multi-Asset Scaling, Dynamic Governance, and Convex Constrained Capital Allocation

**Version:** 1.1

**Date:** December 4, 2026

**Prepared By:** Pinaki Bhattacharyya

**Reference Codebase:** `tail_risk_alloc` (Python Prototype — Gates A–C Verified)

**Base Currency & Strategic Clock:** Indian Rupee (`INR`) | Synchronized Daily Close-to-Close ($\Delta t = 1/252$ trading years) coupled with 5-minute / 15-minute intra-horizon path tracking and global multi-timezone alignment

---

## Epistemic Scope & Governance Disclosure

`[Synthetic design choice]` `[Conservative policy assumption]` This monograph provides the complete mathematical foundations, architectural trade-offs, operational constraints, and validation protocols for an institutional multi-strategy risk and capital allocation engine (`tail_risk_alloc`). Empirical prototype diagnostics referenced herein are generated on a controlled, strictly causal synthetic dataset (`timestamp <= as_of`, `seed = 42`) engineered to verify mathematical coherence, option convexity, regime-coupled liquidity amplification, and zero-look-ahead causality. Synthetic prototype results **do not** establish live market alpha, calibrated exchange order-book impact during circuit breakers, or live clearing-house margin adequacy; deployment with institutional capital is strictly gated behind the independent Model Risk Management (MRM) and Risk Operations certification phases detailed in Section 5.

---

## Table of Contents

* **Front Matter & Global Conventions**
  - Epistemic Scope & Governance Disclosure
  - Master Notation, Sign-Convention & Evidence-Label Register

* **1. Executive Summary & Market/Business Scope**
  - 1.1 The Institutional Problem: Why Siloed VaR and Naive Scaling Fail
  - 1.2 Four Structural Pathologies at Institutional Scale (Notional & Global Expansion)
  - 1.3 Recommended Four-Layer Causal Architecture
  - 1.4 360-Degree Interaction Map Across Q1–Q6 and Meucci’s $\mathbb{P}$-Measure Ten-Step Framework
  - 1.5 Reference Four-Sleeve Multi-Frequency Portfolio & Epistemic Boundary

* **2. Model Framework and Theory (Q1–Q6)**
  - **2.1 Q1: Portfolio Risk Modelling (Multi-Frequency, Nonlinear, Non-Normal & Changing Dependence)**
    - 2.1.1 Conservation Law of Money, Multi-Frequency Decomposition & Invariant Space
    - 2.1.2 Multi-Timezone Alignment (`native_1d`, `utc_snap`, `2d_block_fhs`, `proxy_synced`) & Schäfer–Guhr Local Normalization
    - 2.1.3 Causal Volatility Filtering (EWMA, HAR-RV, GARCH, GJR-GARCH, Factor-ICA-GARCH)
    - 2.1.4 Volatility & Jump-Risk Extension: BNS Power/Bipower Variation, HAR-CJ-IV & Variance Risk Premium
    - 2.1.5 4-Pillar Global Multi-Asset Regime Detector & Shannon-ESS-Damped Entropy Pooling
    - 2.1.6 Capped-and-Gapped Intraday Stop-Out Path Losses & Full Black–Scholes/Black–76 Option Revaluation
    - 2.1.7 Coherent Tail Risk ($\text{VaR}_\alpha$, Rockafellar–Uryasev $\text{ES}_\alpha$) & Competing Approaches
    - 2.1.8 Q1 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

  - **2.2 Q2: Portfolio Construction and Capital Allocation**
    - 2.2.1 Estimation-Error Maximization & Return Shrinkage ($\omega = 0.35$ vs. Zero-Alpha $\omega = 0$)
    - 2.2.2 Convex Rockafellar–Uryasev CVaR/ES SAA with Exact $\ell_1$ Turnover Slacks ($\Delta w^+, \Delta w^-$)
    - 2.2.3 Solvency-Guarded Downside Log-Growth, $\ell_2$ Concentration & Minimum-Torsion $\text{ENB}_{\text{MT}}$
    - 2.2.4 Exact Boundary-Atom Euler ES Attribution, Factor/Hedge Exposure & Constraint Condensation
    - 2.2.5 Damped Constrained ES Risk Budgeting, Bound-Induced Drift & Benchmark Comparators
    - 2.2.6 Q2 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

  - **2.3 Q3: Liquidity-Aware Risk Modelling**
    - 2.3.1 Regime-Coupled Liquidity Parameters & Exogenous/Endogenous Liquidation Fraction ($\psi_s$)
    - 2.3.2 Mode-Coupled Cross-Impact ($q_{i,s}^{\text{eff}}$) & Shared-Mode Liquidation Queues ($T_{i,s}^{\text{eff}}$)
    - 2.3.3 Super-Diffusive / Autocorrelated Multi-Day Exit Drift ($\Phi_{\text{exit}}$) & Joint Loss $\ell_s^{LA}(w)$
    - 2.3.4 Liquidity Score, Portfolio Time-to-Liquidation ($LT_s$), Liquidation Ratios ($LR_s$) & Near-Extreme Crowding
    - 2.3.5 Siloed Multi-Venue Collateral Waterfall & 99th-Percentile Intraday Variation Margin
    - 2.3.6 Q3 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

  - **2.4 Q4: Dynamic Risk Management**
    - 2.4.1 Decision Hierarchy & Four-State Hysteresis Governance Machine (`Normal -> Caution -> Stress -> Recovery`)
    - 2.4.2 Four Observable Trigger Classes (Tail, Q3 Liquidity, Strategy P&L Drift, Concentration)
    - 2.4.3 Component-ES Targeted Trimming & Pro-Cyclical Fire-Sale Moderation
    - 2.4.4 Audited Manual Overrides & Asymmetric Recovery Confirmation Streaks
    - 2.4.5 Greek Overrides in Daily P&L Attribution & Governance
    - 2.4.6 Q4 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

  - **2.5 Q5: Model Robustness and Validation**
    - 2.5.1 Strict Point-in-Time Causality (`timestamp <= as_of`) & Future-Perturbation Invariance
    - 2.5.2 VaR Coverage, Markov Independence & Regime-Stratified Diagnostics
    - 2.5.3 McNeil–Frey Standardized ES Violation Residuals ($\hat{K}_{t+1}$), Bootstrap & Fissler–Ziegel Joint Scoring
    - 2.5.4 QRM Section 9.3.4 & Extended Competing Tail-Model Benchmarks (8-Model Rolling Framework)
    - 2.5.5 POT-GPD Tail-Extrapolation Guardrails ($N_u \ge 10$), Threshold Grids, Extremal Index & Epps/Refresh-Time Audits
    - 2.5.6 Q5 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

  - **2.6 Q6: Practical Implementation and Scalability**
    - 2.6.1 Integer Lot Rounding, Post-Rounding Feasibility & Operational Separation of Intraday Controls
    - 2.6.2 Decoupled Two-Tier Compute Architecture & Conic SOCP/MILP Solver Scaling
    - 2.6.3 Universal Strategy Onboarding (`StrategyOnboardingSpec`) & Factor-Space Crowding Control
    - 2.6.4 Pluggable Pricing, Liquidity, Margin & Multi-Market FX Adapters
    - 2.6.5 Q6 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

* **3. Data Inputs and Outputs**
  - 3.1 Canonical Four-Table Input Schema & Machine-Readable JSON Contract
  - 3.2 Ingestion Pipeline, Causality Enforcement & Staleness Gating
  - 3.3 Data Output Artifacts, Manifests & Visualization Suite
    - 3.3.1 Notional Scale-Up P&L & Tail-Loss Attribution Waterfall
    - 3.3.2 Complete Output Artifact Manifest

* **4. Detailed Model Testing Plan**
  - 4.1 Gate A: Mathematical Coherence, Pricing/Greek & Liquidity Monotonicity Suite
  - 4.2 Gate B: Vertical Slice, Allocation Feasibility & 4-State Governance Suite
  - 4.3 Gate C: Statistical Backtesting, Competing Tail Benchmarks & Reporting Suite
  - 4.4 Synthetic Stylized-Facts Verification (Moses, Noah, Zumbach & Epps Diagnostics)

* **5. Validation and Implementation Roadmap**
  - 5.1 Governance Separation: Track A (Independent MRM) vs. Track B (Risk Ops / Trading)
  - 5.2 Consolidated Institutional Model-Risk Register
  - 5.3 Four-Phase Production Deployment Roadmap (Weeks 1–11+; INR 150 Cr to INR 800+ Cr)
  - 5.4 Daily Unexplained P&L Tracking for `nifty_opt_carry_1d`

* **6. Conclusion**
* **7. Future Directions and Expansion Scope (Multi-Market, Multi-Frequency, Multi-Asset)**
  - 7.1 Multi-Asset Expansion (Fixed Income, Rates, Credit, Commodities & Volatility Surfaces)
  - 7.2 Multi-Frequency & Intraday Microstructure Expansion
  - 7.3 Multi-Market & Global Institutional Scaling
  - 7.4 Arbitrage-Free Volatility Surfaces, Skew-Adjusted Greeks & Vola-P&L Attribution
* **8. References**

---

## Master Notation, Sign-Convention & Evidence-Label Register

To maintain unambiguous mathematical continuity across all six frameworks (Q1–Q6), the following global conventions apply throughout this monograph.

Displayed equations use section-based identifiers: the first two fields identify the numbered section and subsection, and the final field is the equation's sequence within that subsection (for example, `(2.1.1)`). Section 7 follows the same convention, so its equations are numbered `(7.4.1)` onward. Internal references use the exact displayed identifier. Parenthetical author–date citations correspond to the numbered entries in Section 8; cited reports and supervisory guidance are listed separately from peer-reviewed research where appropriate.

### Global Conventions & Symbol Table

| Symbol / Convention | Domain / Type | Definition |
| --- | --- | --- |
| $L = -\Delta V$ | $\mathbb{R}$ (INR) | **Universal Loss Convention:** Positive values denote financial losses; negative values denote gains. |
| $t_0$ (`as_of`) | `datetime64[ns]` | Point-in-time causal valuation cut-off; every data slice strictly enforces `timestamp <= as_of`. |
| $k \in \lbrace1, \dots, K\rbrace$ | Index | Strategy sleeve index ($K = 4$ in the reference portfolio; scalable to $K \ge 30$). |
| $i \in \lbrace1, \dots, N\rbrace$ | Index | Tradable instrument index ($N = 7$ in the reference portfolio). |
| $d \in \lbrace1, \dots, D\rbrace$ | Index | Underlying market risk-driver index (e.g., NIFTY spot, equity factor, stat-arb spread, ATM IV). |
| $s \in \lbrace1, \dots, S\rbrace$ | Index | Joint scenario index partitioned into FHS draws ($S_{\text{FHS}}$) and deterministic stress shocks ($\mathcal{Q}$). |
| $w \in \mathbb{R}_+^K$ | Vector | Portfolio sleeve capital-allocation weights (unit exposure multipliers). |
| $\Delta w^+, \Delta w^- \in \mathbb{R}_+^K$ | Vectors | Non-negative turnover decomposition: $w_t - w_{t-1} = \Delta w^+ - \Delta w^-$, with $\lVert\Delta w\rVert_1 = \mathbf{1}^\top(\Delta w^+ + \Delta w^-)$. |
| $\ell_s^M(w), \ell_s^{LA}(w)$ | $\mathbb{R}$ (INR) | Scenario $s$ portfolio market loss and joint liquidity-adjusted loss, respectively. |
| $\widehat{\text{VaR}}_\alpha, \widehat{\text{ES}}_\alpha$ | $\mathbb{R}$ (INR) | Empirical/scenario Value-at-Risk ($\alpha_{\text{VaR}} = 0.99$) and Expected Shortfall ($\alpha_{\text{ES}} = 0.975$). |
| $\text{RV}_t, \text{BPV}_t, \text{TPQ}_t$ | $\mathbb{R}_+$ | Daily Realized Variance, Realized Bipower Variation, and Tri-Power Quarticity from intraday returns. |
| $C_t, J_t, \text{VRP}_t$ | $\mathbb{R}_+, \mathbb{R}$ | Continuous diffusive variance, discrete jump variance (BNS test), and ex-ante Variance Risk Premium. |
| $\omega \in [0, 1]$ | Scalar | Expected-return shrinkage intensity ($\omega = 0.35$ baseline; $\omega = 0$ mandatory zero-alpha baseline). |
| $\psi_s \in [0, 1]$ | Scalar | Scenario $s$ total liquidation fraction combining exogenous forced unwinds and endogenous loss amplification. |
| $T_{i,s}^{\text{eff}}(w)$ | $\mathbb{R}_+$ (days) | Effective multi-day liquidation horizon for instrument $i$ in scenario $s$ accounting for shared-mode queues. |
| $\text{ENB}_{\text{MT}}(w)$ | $[1, K]$ | Correlation-normalized Minimum-Torsion Effective Number of Bets. |
| $\hat{K}_{t+1}$ | $\mathbb{R}$ | McNeil–Frey standardized ES violation residual conditioned on a VaR breach. |

### Mandatory Epistemic Evidence Labels

Every theoretical claim, parameter choice, and architectural decision in this monograph is explicitly tagged with one of five canonical evidence labels:

* **`[Established result]`** — Proven mathematical theorem, statistical estimator, or empirical stylized fact documented in peer-reviewed literature.
* **`[Empirical estimate]`** — Parameter estimated from historical or rolling-window data, carrying finite-sample estimation uncertainty.
* **`[Conservative policy assumption]`** — Deliberate institutional risk limit, buffer, shrinkage factor, or governance hysteresis rule.
* **`[Synthetic design choice]`** — Controlled simulation parameter or stylized reference-portfolio specification used for prototype verification.
* **`[Proposed synthesis / innovation]`** — Integrated architectural design combining multiple quantitative layers across Q1–Q6.

---

## 1. Executive Summary & Market/Business Scope

### 1.1 The Institutional Problem: Why Siloed VaR and Naive Scaling Fail

Institutional multi-strategy portfolios combine heterogeneous trading sleeves that operate across incompatible execution clocks (5-minute intraday trend, 15-minute statistical arbitrage, daily multi-factor equities, and nonlinear index option carry), exhibit strongly non-normal return distributions, and share latent exposures to common liquidity and funding regimes. `[Established result]` Empirical market return series universally violate i.i.d. Gaussian assumptions: they exhibit heavy power-law tails, multi-scale volatility clustering, residual leptokurtosis even after conditional variance filtering, asymmetric spot–volatility leverage effects, and abrupt correlation convergence during market dislocations (Cont, 2001; Lux & Alfarano, 2016; Münnix et al., 2012).

Legacy risk frameworks that sum standalone sleeve Value-at-Risk (VaR) limits or scale intraday volatility by $\sqrt{T}$ fail structurally for three mathematical reasons:

1. **Non-subadditivity of VaR:** `[Established result]` VaR fails the coherence axiom of subadditivity under heavy-tailed or nonlinear (short-option) payoffs, allowing a portfolio to appear diversified while accumulating catastrophic left-tail concentration (McNeil, Frey, & Embrechts, 2015).
2. **Breakdown of $\sqrt{T}$ scaling:** `[Established result]` Square-root-of-time scaling requires i.i.d. zero-autocorrelation increments and static buy-and-hold positions; it fails under volatility clustering, discontinuous overnight jumps, path-dependent intraday stop-outs, and active high-frequency rebalancing.
3. **Siloed market, liquidity, and allocation optimization:** Measuring market risk in isolation from stressed liquidation costs, clearing-venue margin requirements, and portfolio optimization produces fragile allocations that suffer severe pro-cyclical fire-sale drawdowns precisely when liquidity evaporates (Brunnermeier & Pedersen, 2009; Roncalli et al., 2021).

### 1.2 Four Structural Pathologies at Institutional Scale (Notional & Global Expansion)

While simplified single-market risk prototypes can appear well-behaved at small notional sizes, scaling an institutional multi-strategy book to **INR 800+ Crores** and expanding across global timezones (Tokyo, Mumbai, London, New York) exposes four acute structural pathologies:

1. **Nonsynchronous Global Closes & Phantom Diversification (Epps Effect):** Aligning stale Asian/Indian closes with live European and US closes on a naive 1-day calendar artificially depresses contemporaneous correlations, creating illusory diversification that vanishes during multi-day global contagion (Epps, 1979; Schäfer & Guhr, 2010; Barndorff-Nielsen et al., 2011).
2. **Intraday Path-Dependence & Forced Stop-Out Slippage:** Linearly rescaling historical intraday P&L by daily volatility ignores intra-horizon peak-to-trough drawdowns, automated kill-switch triggers, circuit-breaker gap-through slippage, and intraday variation-margin (VM) calls occurring hours before end-of-day settlement.
3. **Cross-Impact Across Shared Underlying Risk Modes:** At INR 800+ Cr notional, simultaneously unwinding index futures, option wings, and correlated cash-equity baskets hits the same underlying market risk mode; diagonal per-instrument impact models systematically understate joint liquidation costs and exit queues (Mastromatteo, Benzaquen, Eisler, & Bouchaud, 2017; Bouchaud, Bonart, Donier, & Gould, 2018).
4. **Siloed Clearing-Venue Collateral & Pro-Cyclical Fire-Sale Traps:** Excess collateral posted at one central counterparty (CCP) or prime broker cannot offset an intraday margin call at another venue, while naive daily re-optimization during dislocations forces blanket liquidations into peak bid–ask spreads, amplifying realized drawdown (Brunnermeier & Pedersen, 2009; Roncalli et al., 2021).

### 1.3 Recommended Four-Layer Causal Architecture

`[Proposed synthesis / innovation]` To resolve these pathologies without relying on a single fragile statistical model, we architect a **four-layer causal risk and capital allocation system** operating on a common daily close-to-close horizon in INR (`timestamp <= as_of`):

$$
\begin{gathered} \text{Synchronized Positions, Orders, and Marks } (t \le t_0)\\ \downarrow\\ \text{Global Multi-Timezone Scenario and Regime Engine (Q1)}\\ \downarrow\\ \text{Joint Market + Mode-Coupled Cross-Impact Liquidity P and L, and Multi-Venue Funding (Q3)}\\ \downarrow\\ \text{Convex RU-CVaR/ES SAA Allocation (Q2) and 4-State Hysteresis Governance (Q4)} \end{gathered}
```

**(1.1)**

No single quantitative model dominates across all market states: pure Filtered Historical Simulation (FHS) is bounded by historical shock support; pure Peaks-Over-Threshold Generalized Pareto (POT-GPD) suffers from finite-sample shape ($\hat{\xi}$) variance and exceedance clustering; deterministic stress tests lack coherent probability weighting; and unregularized sample-input optimization acts as an estimation-error maximizer (Fabozzi, Kolm, Pachamanova, & Focardi, 2007; Rebonato, 2010; Longin, 2017). Our hybrid architecture assigns each methodology strictly to its domain of validity:

* **Q1 (Risk Engine):** Multi-timezone invariant alignment (`native_1d`, `utc_snap`, `2d_block_fhs`, `proxy_synced`), Schäfer–Guhr local normalization, causal EWMA volatility filtering ($\lambda = 0.94$ default, with HAR-RV, GARCH, GJR-GARCH, Factor-ICA-GARCH, and opt-in BNS Power/Bipower Variation jump detection + HAR-CJ-IV / VRP extensions), a 4-pillar global composite regime detector feeding Shannon-ESS-damped Entropy Pooling, capped-and-gapped intraday stop-out losses, deterministic contagion stress scenarios, and full Black–Scholes/Black–76 option revaluation.
* **Q2 (Capital Allocation):** Convex Rockafellar–Uryasev CVaR/ES Sample-Average Approximation (`constrained_saa` and mandatory `zero_alpha_saa` at $\omega = 0$) with shrunk expected returns ($\omega = 0.35$), exact $\ell_1$ turnover slacks ($\Delta w^+, \Delta w^-$), solvency-guarded downside log-growth, $\ell_2$ concentration, and Minimum-Torsion $\text{ENB}_{\text{MT}}$ crowding penalties under hard ES, stress, margin, leverage, and liquidation-horizon caps.
* **Q3 (Liquidity & Funding):** Joint market–liquidity scenario loss $\ell_s^{LA}(w)$ embedding regime-coupled spreads, exogenous + endogenous liquidation $\psi_s$, mode-coupled cross-impact ($q_{i,s}^{\text{eff}}$), and super-diffusive multi-day exit drift ($\Phi_{\text{exit}}$), paired with a strictly separate siloed multi-venue collateral and 99th-percentile intraday VM waterfall.
* **Q4 (Dynamic Governance):** Causal 4-state hysteresis machine (`Normal -> Caution -> Stress -> Recovery`) coupled to tail, Q3 liquidity, strategy drift, and concentration triggers, trimming top component-ES contributors first while moderating immediate haircuts under severe illiquidity.
* **Q5 (Robustness & Validation):** Strict `timestamp <= as_of` causality, Kupiec/Christoffersen and regime-stratified VaR tests, McNeil–Frey standardized ES residuals ($\hat{K}_{t+1}$) with nonparametric bootstrap, Fissler–Ziegel joint scoring, 8 competing tail benchmarks (`QRM 9.3.4` + extended), POT-GPD ($N_u \ge 10$) diagnostics, and Epps/refresh-time covariance audits.
* **Q6 (Implementation & Scalability):** Decoupled two-tier compute separating shared risk-driver scenario generation from fast $K$-sleeve convex allocation, integer lot rounding with post-rounding feasibility checks, universal strategy onboarding (`StrategyOnboardingSpec`), and pluggable pricing/liquidity/margin/FX adapters.

### 1.4 360-Degree Interaction Map Across Q1–Q6 and Meucci’s $\mathbb{P}$-Measure Ten-Step Framework

`[Established result]` `[Proposed synthesis / innovation]` The `tail_risk_alloc` directed acyclic graph (DAG) instantiates Meucci’s (2011) ten-step *Prayer* in the physical probability measure ($\mathbb{P}$) rather than the risk-neutral pricing measure ($\mathbb{Q}$), extending **P1–P8** and **P10** for multi-frequency trading, global timezones, and cross-impact liquidity while deliberately decoupling real-time limit-order-book execution (**P9**) into a dedicated production Intraday Risk Ops daemon:

| Meucci $\mathbb{P}$-Step | Core Framework Link | Mathematical Role & Cross-Layer Interaction | Prototype Module |
| --- | --- | --- | --- |
| **P1: Invariants** | **Q1** | Multi-timezone alignment (`utc_snap`, `2d_block_fhs`, `proxy_synced`) & Schäfer–Guhr local normalization. | `scenarios.py` |
| **P2: Estimation** | **Q1, Q5** | Causal EWMA/HAR-RV/GARCH/GJR/ICA filtering, BNS jump/HAR-CJ-IV/VRP extension, 4-pillar global regime detector & ESS-damped Entropy Pooling. | `scenarios.py` |
| **P3: Projection** | **Q1** | Synchronized 1-day common-horizon projection + deterministic contagion stress library. | `scenarios.py`, `config.py` |
| **P4: Pricing** | **Q1, Q3** | Full Black–Scholes/Black–76 option revaluation + mode-coupled cross-impact & super-diffusive exit drift. | `pricing.py`, `liquidity.py` |
| **P5: Aggregation** | **Q1, Q3** | Conservation of linear currency P&L (INR): netted EOD inventory + capped-and-gapped 5m/15m intraday path loss. | `scenarios.py`, `liquidity.py`, `risk.py` |
| **P6: Attribution** | **Q2, Q4, Q6** | Exact boundary-atom Euler ES, marginal LA ES, $\text{ENB}_{\text{MT}}$, factor/hedge shares & constraint condensation. | `risk.py`, `report.py` |
| **P7: Evaluation** | **Q1–Q3, Q5** | $\widehat{\text{ES}}_{97.5\char37}^{LA}$, $\widehat{\text{VaR}}_{99\char37}^{LA}$, stress floors, Liquidity Score, multi-venue funding waterfall & EVT/Epps checks. | `risk.py`, `liquidity.py`, `validate.py` |
| **P8: Optimization** | **Q2, Q4, Q6** | Convex RU-CVaR/ES SAA with $\ell_1$ turnover slacks, lot rounding & 4-state hysteresis governance overlay. | `allocate.py` |
| **P9: Execution** | **Q3, Q6** | Out of prototype scope; approximated at boundary via cross-impact, $\ell_1$ slacks & production Risk Ops daemon. | `liquidity.py`, `allocate.py` |
| **P10: Ex-Post** | **Q5** | Zero-look-ahead rolling OOS backtests, 8 tail-model comparators, McNeil–Frey bootstrap, FZ score & Epps audits. | `validate.py` |

**Feedback Loops (360-Degree Coupling):**

* **Q1 $\rightarrow$ Q3 $\rightarrow$ Q2:** Scenario regimes from Q1 jointly drive market losses $\ell_s^M(w)$ and stressed liquidity/cross-impact costs in Q3 to form $\ell_s^{LA}(w)$, which directly constrains the convex SAA optimizer in Q2.
* **Q3 & Q2 $\rightarrow$ Q4 $\rightarrow$ Q2:** Deteriorating Q3 liquidity metrics (`max_liq_days`, `min_liq_ratio_1d`, `1 - liquidity_score`) and Q2 concentration/attribution metrics (`max_sleeve_es_share`, $\text{ENB}_{\text{MT}}$) drive Q4 governance state transitions, which dynamically tighten Q2 caps and scale gross exposure while moderating single-step cuts in illiquid markets.
* **Q5 $\rightarrow$ Q1–Q4 & Q6:** Independent MRM validation in Q5 audits causality, coverage, ES residuals, and Epps correlation integrity across Q1–Q4, gating the phased Q6 production deployment from INR 150 Cr to INR 800+ Cr.

### 1.5 Reference Four-Sleeve Multi-Frequency Portfolio & Epistemic Boundary

`[Synthetic design choice]` To test all six frameworks end-to-end on a concrete institutional book spanning Indian cash equities, index futures, and nonlinear index options, the prototype evaluates a four-sleeve INR portfolio (`initial_nav_inr = 1.0e8` baseline, swept via `nav_override` to INR 800+ Cr):

| Sleeve ID | Native Clock | Instrument / Payoff Structure | Primary Risk & Liquidity Role in Prototype |
| --- | --- | --- | --- |
| `nifty_trend_5m` | 5-minute | Linear NIFTY futures (`NIFTY_FUT_01`) | Intraday path/whipsaw risk, stop-out slippage, directional beta; coupled to `NIFTY_EQ_MODE`. |
| `eq_statarb_15m` | 15-minute | Low-beta cash-equity basket (`EQ_STATARB_BASKET`) | Calm-regime diversifier; stress correlation flip, Epps attenuation & `INDIA_EQ_MODE` cross-impact. |
| `eq_factor_1d` | Daily | Multi-factor cash-equity basket (`EQ_FACTOR_BASKET`) | Multi-day co-movement, gap risk, super-diffusive exit horizon & `PRIME_EQ` collateral. |
| `nifty_opt_carry_1d` | Daily + intraday | Short NIFTY strangle + **defined long OTM wings** (4 European BS legs) | Nonlinear spot/IV convexity, skew/term-structure risk, distinct ATM/Wing buckets & stressed CCP SPAN margin. |

**Epistemic Boundary:**

* **What the synthetic prototype establishes:** Internal mathematical coherence, sign/monotonicity identities, zero-look-ahead causality, liquidity amplification of ES, pre/post-rounding constraint feasibility, capacity scaling mechanics, and relative stability of Constrained SAA versus five competing allocation benchmarks.
* **What the synthetic prototype cannot establish:** Live NSE strategy alpha, true empirical tail index $\xi$, exchange order-book depth during circuit breakers, or live clearing-house margin calls—all of which are addressed via the Phase 1–4 production calibration and shadow-mode MRM audit in Section 5.

---

## 2. Model Framework and Theory (Q1–Q6)

### 2.1 Q1: Portfolio Risk Modelling (Multi-Frequency, Nonlinear, Non-Normal & Changing Dependence)

**Core Question Addressed (Q1):** *How should risk be measured and aggregated across strategies operating at different frequencies, exhibiting potentially nonlinear payoffs, non-normal return distributions and changing dependence structures?*

#### 2.1.1 Conservation Law of Money, Multi-Frequency Decomposition & Invariant Space
<a id="eq-2-1-2"></a>


`[Established result]` Following the formal risk-mapping framework of McNeil, Frey, & Embrechts (2015) and Meucci (2005, 2011), let $(\Omega, \mathcal{F}, \mathbb{P})$ denote the physical probability space and let $V_t = f(t, \mathbf{Z}_t)$ represent the mark-to-market value of a portfolio at time $t$ as a measurable function of a $D$-dimensional vector of observable market risk factors $\mathbf{Z}_t = (Z_{t,1}, \dots, Z_{t,D})^\top \in \mathbb{R}^D$. Over a synchronized one-day strategic risk horizon $\Delta t = 1/252$ trading years in base currency INR, the one-period portfolio loss is defined under the universal actuarial sign convention as:

```math
L_{t+1} := -\Delta V_{t+1} = -\bigl(V_{t+1} - V_t\bigr) = -\Bigl(f\bigl(t + \Delta t,\mspace{3mu} \mathbf{z}_t + \mathbf{X}_{t+1}\bigr) - f(t, \mathbf{z}_t)\Bigr),
```

**(2.1.1)**

where $\mathbf{X}_{t+1} := \mathbf{Z}_{t+1} - \mathbf{Z}_t$ denotes the vector of risk-factor changes (invariants) over $[t, t+\Delta t]$.

`[Established result]` `[Proposed synthesis / innovation]` Classical static risk mapping assumes fixed portfolio composition and zero intermediate cash flows over $\Delta t$. While adequate for buy-and-hold daily sleeves, this assumption breaks down for 5-minute (`nifty_trend_5m`) and 15-minute (`eq_statarb_15m`) algorithmic strategies that actively turn over inventory intraday and exhibit frequency-dependent stylized facts (U-shaped intraday volatility seasonality, microstructure noise, and path-dependent stop-outs). Rather than applying invalid $\sqrt{T}$ scaling across incompatible clocks—which fails under volatility clustering, jumps, and active rebalancing—our architecture projects risk drivers in **invariant space** (log-spot returns, log-factor returns, spread increments, log-IV changes) and aggregates exposures in **linear currency P&L (INR)** via Meucci’s *conservation law of money*. For sleeve weights $w = (w_1, \dots, w_K)^\top \in \mathbb{R}_+^K$ in scenario $s \in \lbrace1, \dots, S\rbrace$, total market loss decomposes into netted end-of-day (EOD) inventory revaluation plus coupled intra-horizon trading loss:

```math
\ell_s^{M}(w) = \sum_{k=1}^K w_k \mspace{3mu}\tilde{\ell}_{k,s}^{\text{intraday}} + \sum_{k=1}^K w_k \mspace{3mu}\ell_{k,s}^{\text{EOD}},
```

**(2.1.2)**

where $\ell_{k,s}^{\text{EOD}} = -\sum_{i \in \mathcal{I}_k} q_{k,i,t_0}\mspace{3mu} \Delta P_{i,s}$ is the exact currency revaluation of sleeve $k$’s EOD positions under scenario $s$, and $\tilde{\ell}_{k,s}^{\text{intraday}}$ is the regime- and path-coupled intra-horizon loss (zero for pure daily sleeves).

#### 2.1.2 Multi-Timezone Alignment & Schäfer–Guhr Local Normalization

`[Established result]` `[Proposed synthesis / innovation]` When scaling from domestic Indian markets to global multi-timezone books (Tokyo, Mumbai, London, New York), aligning asynchronous exchange closes on a naive 1-day calendar induces severe **Epps correlation attenuation**, artificially depressing contemporaneous cross-region correlations and creating phantom diversification that collapses during global contagion (Epps, 1979; Schäfer & Guhr, 2010; Barndorff-Nielsen et al., 2011). On strictly causal history (`timestamp <= as_of`), `align_global_invariants` (`scenarios.py`) supports four invariant-alignment modes:

1. **`native_1d` (Domestic Baseline):** Standard 1-day increments $x_{u,d} = z_{u,d} - z_{u-1,d}$ for co-located NSE risk drivers.
2. **`utc_snap` (Synchronized UTC Snapshot):** Evaluates synchronized UTC valuation marks while enforcing a hard staleness gate (the `quote_timestamp_utc` lag must be at most `max_staleness_hours`), rejecting post-cutoff or stale quotes.
3. **`2d_block_fhs` (Overlapping 2-Day Block Increments):** Constructs normalized 2-day overlapping increments to absorb cross-timezone close lags prior to standardized residual extraction:

```math
x_{u,d}^{(2\text{d})} = \frac{z_{u,d} - z_{u-2,d}}{\sqrt{2}}.
```

**(2.1.3)**

4. **`proxy_synced` (Causal Proxy Beta-Bridging):** Causally estimates each non-proxy driver’s sensitivity $\hat{\beta}_{t,d}$ to a live global proxy factor strictly on prior history ($u < t$) and updates stale local increments with contemporaneous proxy shock transmission.

`[Established result]` Because financial time series exhibit non-stationary local volatility and drift, raw sample correlations conflate true co-movement with regime-level variance shifts (Schäfer & Guhr, 2010; Schmitt et al., 2013). To uncover stable correlation geometry for regime turbulence detection, `align_global_invariants` computes **Schäfer–Guhr locally normalized increments** over a short trailing window $n_{\text{loc}} = 13$ trading days:

```math
\tilde{x}_{u,d} = \frac{x_{u,d} - \bar{x}_{u,d}^{(n_{\text{loc}})}}{\hat{\sigma}_{u,d}^{(n_{\text{loc}})}}, \qquad \bar{x}_{u,d}^{(n_{\text{loc}})} = \frac{1}{n_{\text{loc}}}\sum_{j=0}^{n_{\text{loc}}-1} x_{u-j,d}, \qquad \hat{\sigma}_{u,d}^{(n_{\text{loc}})} = \sqrt{\frac{1}{n_{\text{loc}}-1}\sum_{j=0}^{n_{\text{loc}}-1}\bigl(x_{u-j,d} - \bar{x}_{u,d}^{(n_{\text{loc}})}\bigr)^2}.
```

**(2.1.4)**

#### 2.1.3 Causal Volatility Filtering (EWMA, HAR-RV, GARCH, GJR-GARCH & Factor-ICA-GARCH)
<a id="eq-2-1-6"></a>


`[Established result]` Empirical returns exhibit strong squared-return autocorrelation (volatility clustering) yet retain heavy tails and skewness even after conditional variance normalization (Cont, 2001). For each risk driver $d \in \lbrace1, \dots, D\rbrace$, the primary scenario engine (`vol_model="ewma"` default) applies a strictly causal **Exponentially Weighted Moving Average (EWMA)** variance filter ($\lambda = 0.94$) to strip out short-term volatility clustering and extract standardized historical innovations:

```math
\hat{\sigma}_{u,d}^2 = \lambda \hat{\sigma}_{u-1,d}^2 + (1 - \lambda) x_{u-1,d}^2, \qquad \hat{\varepsilon}_{u,d} = \frac{x_{u,d}}{\hat{\sigma}_{u,d}}.
```

**(2.1.5)**

To rescale historical common-date innovation vectors $\hat{\boldsymbol{\varepsilon}}_{u^*} = (\hat{\varepsilon}_{u^*,1}, \dots, \hat{\varepsilon}_{u^*,D})^\top$ to the current volatility state at cut-off $t_0$, Filtered Historical Simulation (FHS) forms scenario shocks $\mathbf{x}_s = \operatorname{diag}(\hat{\boldsymbol{\sigma}}_{t_0+1}) \hat{\boldsymbol{\varepsilon}}_{u^*(s)}$, preserving empirical heavy tails, skewness, and contemporaneous cross-driver co-movement without fragile high-dimensional parametric copulas.

`[Empirical estimate]` `[Proposed synthesis / innovation]` Because single-parameter EWMA can lag abrupt leverage-driven volatility spikes or multi-scale intraday cascades, `scenarios.py` implements four causal alternative volatility engines for short-horizon regime acceleration and Track A MRM benchmarking:

* **Causal HAR-RV (`compute_har_rv_forecast`):** Ridge-regularized Heterogeneous Autoregressive Realized Volatility combining 1-day, 5-day, and 22-day realized variance components to capture multi-scale volatility persistence (Corsi, 2009; Christoffersen, 2012).
* **GARCH(1,1) (`garch_norm` / `garch_t`):** Standard conditional variance $\hat{\sigma}_{u,d}^2 = \omega_d + \alpha_d x_{u-1,d}^2 + \beta_d \hat{\sigma}_{u-1,d}^2$ under Gaussian or Student-$t$ innovations.
* **Threshold / Leverage GJR-GARCH(1,1) (`garch_gjr`):** Captures asymmetric downside volatility amplification (QRM Section 4.2.3; Black, 1976):

```math
\hat{\sigma}_{u,d}^2 = \omega_d + \bigl(\alpha_d + \gamma_d \mathbb{I}_{\lbrace{}x_{u-1,d} < 0\rbrace}\bigr) x_{u-1,d}^2 + \beta_d \hat{\sigma}_{u-1,d}^2.
```

**(2.1.6)**

* **Orthogonal Factor-ICA-GARCH (`compute_factor_ica_garch_volatility`):** Applies causal whitening and FastICA rotation to extract statistically independent latent factors, fitting univariate GARCH(1,1) variance filters to each orthogonal factor before rotating back to driver space.

#### 2.1.4 Volatility & Jump-Risk Extension: BNS Power/Bipower Variation, HAR-CJ-IV & Variance Risk Premium
<a id="eq-2-1-8"></a>
<a id="eq-2-1-10"></a>


`[Established result]` `[Proposed synthesis / innovation]` While causal EWMA ($\lambda = 0.94$) and daily HAR-RV (`compute_har_rv_forecast`) capture diffusive volatility clustering cleanly, close-to-close variance filters conflate **persistent continuous diffusive volatility** with **transient discrete price jumps** and omit forward-looking risk information embedded in option-implied volatility ($\mathbb{Q}$-measure). For Phase 2 scaling across intraday index futures (`nifty_trend_5m`) and short-gamma option carry (`nifty_opt_carry_1d`), the risk engine supports an opt-in jump-and-VRP overlay (`use_vrp_jump_overlay=True`) grounded in three high-frequency econometric pillars:

1. **Nonparametric Jump Detection via Power & Bipower Variation (`compute_bns_jump_decomposition`):** Following Barndorff-Nielsen & Shephard (2004, 2006) and the finite-sample ratio refinement of Huang & Tauchen (2005), let $\lbrace{}r_{t,j}\rbrace_{j=1}^{M}$ denote $M$ intraday log-returns on trading day $t$ (e.g., $M = 75$ five-minute bars matching `intraday_bars_5m`, with optional lag-2 staggered bipower variation to neutralize microstructure bid–ask bounce). Total quadratic variation is decomposed via Realized Variance ($\text{RV}_t$), Realized Bipower Variation ($\text{BPV}_t$, which annihilates isolated finite-activity jumps as $M \to \infty$), and Realized Tri-Power Quarticity ($\text{TPQ}_t$, using $p = 4/3$ power variation for finite-sample variance stability):

```math
\begin{gathered}
\text{RV}_t = \sum_{j=1}^{M} r_{t,j}^2, \qquad \text{BPV}_t = \mu_1^{-2}\frac{M}{M-1}\sum_{j=2}^{M} \lvert r_{t,j}\rvert\mspace{3mu}\lvert r_{t,j-1}\rvert, \\
\text{TPQ}_t = M\mspace{3mu}\mu_{4/3}^{-3}\frac{M}{M-2}\sum_{j=3}^{M} \lvert r_{t,j}\rvert^{4/3}\mspace{3mu}\lvert r_{t,j-1}\rvert^{4/3}\mspace{3mu}\lvert r_{t,j-2}\rvert^{4/3},
\end{gathered}
```

**(2.1.7)**

where $\mu_1 = \sqrt{2/\pi} \approx 0.797885$ and $\mu_{4/3} = 2^{2/3}\Gamma(7/6)/\Gamma(1/2) \approx 0.830861$. Under the continuous-path null $H_0$ (no jumps), the BNS ratio test statistic $Z_t$ is asymptotically standard normal, yielding the strictly causal continuous ($C_t$) and discrete jump ($J_t$) variance decomposition at significance level $\alpha_J$ (e.g., $\alpha_J = 0.01 \implies z_{0.99} = 2.326$):

```math
Z_t = \frac{\bigl(\text{RV}_t - \text{BPV}_t\bigr)/\text{RV}_t}{\sqrt{\bigl(\mu_1^{-4} + 2\mu_1^{-2} - 5\bigr)\mspace{3mu}\frac{1}{M}\max\mspace{-3mu}\left(1,\mspace{3mu}\frac{\text{TPQ}_t}{\text{BPV}_t^2}\right)}}, \qquad J_t = \mathbb{I}_{\lbrace{}Z_t > z_{1-\alpha_J}\rbrace}\max\bigl(\text{RV}_t - \text{BPV}_t,\mspace{3mu} 0\bigr), \qquad C_t = \text{RV}_t - J_t.
```

**(2.1.8)**

Separating $C_t$ from $J_t$ prevents an isolated intraday discontinuity from inflating diffusive volatility forecasts for weeks, while flagging genuine jump days immediately for regime and stress governance (Longin, 2017; McNeil, Frey, & Embrechts, 2015). When intraday bars are unavailable for a global driver, a rolling daily window ($M = 20$ strictly on $u \le t$) provides a low-frequency fallback proxy.

2. **Joint $\mathbb{P}$-Measure HAR-CJ-IV & $\mathbb{Q}$-Measure HAR-IV Forecasting (`compute_har_iv_vrp_state`):** Extending the parsimonious Heterogeneous Autoregressive (HAR) framework of Corsi (2009) and Christoffersen (2012, Ch. 5) to jump-separated HAR-CJ (Andersen, Bollerslev, & Diebold, 2007) and implied-volatility-augmented HAR-CJ-IV (Busch, Christensen, & Nielsen, 2011), `scenarios.py` fits strictly causal ridge-regularized regressions (`timestamp <= as_of`) for next-day physical realized variance and next-day implied volatility:

```math
\begin{gathered}
\ln \widehat{\text{RV}}_{t+1} = \beta_0 + \beta_D \ln C_t^{(1\text{d})} + \beta_W \ln C_t^{(5\text{d})} + \beta_M \ln C_t^{(22\text{d})} + \beta_J \ln(1 + J_t) + \beta_{\text{IV}}\ln\bigl(\text{IV}_t^2\bigr), \\
\ln \widehat{\text{IV}}_{t+1} = \gamma_0 + \gamma_D \ln \text{IV}_t + \gamma_W \ln \text{IV}_t^{(5\text{d})} + \gamma_M \ln \text{IV}_t^{(22\text{d})} + \gamma_C \ln\sqrt{C_t} + \gamma_J \ln(1 + J_t) + \gamma_{\text{lev}}\mspace{3mu} r_t^{-},
\end{gathered}
```

**(2.1.9)**

where $r_t^{-} = \min(r_t, 0)$ captures the spot–IV leverage effect. Because jumps $J_t$ are far less persistent than continuous variance $C_t$, HAR-CJ-IV shrinks $\beta_J$ while letting $\beta_{\text{IV}}$ transmit forward-looking event risk (central-bank policy meetings, earnings, expiry cycles) directly into the short-horizon acceleration pillar of the global regime detector.

3. **Ex-Ante Variance Risk Premium ($\text{VRP}_{t_0}$) & Short-Volatility Governance:** Following Bollerslev, Tauchen, & Zhou (2009), the strictly causal ex-ante Variance Risk Premium measures the spread between risk-neutral implied variance ($\mathbb{Q}$) and physical expected realized variance ($\mathbb{P}$):

```math
\text{VRP}_{t_0}^{\text{var}} = \text{IV}_{t_0}^2 - \widehat{\text{RV}}_{t_0+1 \mid t_0}^{\text{HAR-CJ-IV}}, \qquad \text{VRP}_{t_0}^{\text{vol}} = \text{IV}_{t_0} - \sqrt{\widehat{\text{RV}}_{t_0+1 \mid t_0}^{\text{HAR-CJ-IV}}}.
```

**(2.1.10)**

Tracking $\text{VRP}_{t_0}$ alongside its causal expanding z-score (`vrp_zscore`) provides an economically grounded early-warning indicator for `nifty_opt_carry_1d`: persistent positive VRP confirms risk-compensated short-volatility carry, whereas VRP compression or inversion ($\text{VRP}_{t_0} \le 0$ or $z(\text{VRP}_{t_0}) < -1.5$) signals that physical realized volatility has overtaken implied pricing—triggering pre-emptive `Caution` tightening and reduced short-gamma exposure before stop-outs or margin spirals materialize.

#### 2.1.5 4-Pillar Global Multi-Asset Regime Detector & Shannon-ESS-Damped Entropy Pooling

`[Proposed synthesis / innovation]` Binary single-index volatility thresholds (e.g., NIFTY 20-day realized volatility above its expanding 75th percentile) suffer from threshold churn and blindness to non-domestic macro or correlation-breakdown shocks. In `regime_mode="global_continuous_ep"`, `compute_global_regime_state` computes a strictly causal 4-pillar global composite state vector $\mathbf{Y}_{t_0} = (z_{t_0}^{\text{eq}}, z_{t_0}^{\text{macro}}, z_{t_0}^{\text{corr}}, z_{t_0}^{\text{accel}})^\top$:

1. **Regional Equity & Implied Vol Pillar ($z_{t_0}^{\text{eq}}$):** Cross-driver maximum expanding z-score of trailing 20-day volatility across equity and implied-volatility drivers, ensuring a regional dislocation is never diluted by averaging.
2. **Macro, Spread & Funding Pillar ($z_{t_0}^{\text{macro}}$):** Cross-driver maximum expanding z-score across rates, credit/stat-arb spread, and FX funding drivers.
3. **Cross-Asset Correlation Turbulence & Absorption Pillar ($z_{t_0}^{\text{corr}}$):** Maximum expanding z-score of the locally normalized Mahalanobis turbulence distance and top-$k$ PCA Absorption Ratio $\text{AR}_{t_0}$ (Münnix et al., 2012; Guhr & Mühlbacher, 2015):

```math
d_{t_0}^2 = \frac{1}{D}\bigl(\tilde{\mathbf{x}}_{t_0} - \bar{\tilde{\mathbf{x}}}\bigr)^\top \hat{\mathbf{\Sigma}}_{\tilde{x}}^{-1}\bigl(\tilde{\mathbf{x}}_{t_0} - \bar{\tilde{\mathbf{x}}}\bigr).
```

**(2.1.11)**

4. **Volatility Acceleration Pillar ($z_{t_0}^{\text{accel}}$):** Expanding z-score of $\ln\bigl(\hat{\sigma}_{t_0}^{\text{short}} / \hat{\sigma}_{t_0}^{(20)}\bigr)$, incorporating optional intraday HAR-RV / HAR-CJ-IV overrides and BNS jump/VRP cues (Eqs. [(2.1.8)](#eq-2-1-8)–[(2.1.10)](#eq-2-1-10)).

A smooth max-blend composite score $S_{t_0}^{\text{glob}} = \eta_{\max}\max(\mathbf{Y}_{t_0}) + (1 - \eta_{\max})\mathbf{a}^\top \mathbf{Y}_{t_0}$ maps via a bounded logistic function into a continuous global stress probability $\pi_{\text{stress}}(t_0) \in [0.10, 0.90]$.

`[Established result]` `[Conservative policy assumption]` To tilt the prior FHS scenario probabilities $p^{(0)} \in \Delta^{S_{\text{FHS}}-1}$ toward the current regime state and stress views without discarding empirical co-movement, `solve_damped_entropy_pooling` implements Meucci’s (2008) **Entropy Pooling** via Kullback–Leibler (KL) divergence minimization:

```math
q^* = \arg\min_{q \in \Delta^{S_{\text{FHS}}-1}} \sum_{s=1}^{S_{\text{FHS}}} q_s \ln\mspace{-3mu}\left(\frac{q_s}{p_s^{(0)}}\right) \quad \text{s.t.} \quad \mathbf{A}_{\text{eq}} q = \mathbf{b}_{\text{eq}}, \quad \mathbf{A}_{\text{ineq}} q \le \mathbf{b}_{\text{ineq}}.
```

**(2.1.12)**

To prevent extreme views from collapsing probability mass onto a handful of historical dates, we enforce a **Shannon Effective Sample Size (ESS) floor** ($\text{ESS}(q) = \exp(-\sum_s q_s \ln q_s)$):

```math
\frac{\text{ESS}(q^{\text{safe}})}{S_{\text{FHS}}} \ge \rho_{\text{ess}}^{\min} = 0.25, \qquad q^{\text{safe}}(\alpha_{\text{damp}}) = (1 - \alpha_{\text{damp}}) q^* + \alpha_{\text{damp}} p^{(0)},
```

**(2.1.13)**

damping $q^*$ toward $p^{(0)}$ whenever $\text{ESS}(q^*) / S_{\text{FHS}} < 0.25$. Because reweighting historical dates cannot invent unprecedented structural breaks, FHS scenarios are augmented with a deterministic stress library $\mathcal{Q}$ (spot gap + IV spike + correlation convergence, liquidity drought, alpha reversal, and `global_rates_fx_contagion`).

#### 2.1.6 Capped-and-Gapped Intraday Stop-Out Path Losses & Full Option Revaluation

`[Proposed synthesis / innovation]` Linearly rescaling historical intraday P&L by daily volatility understates forced stop-out slippage and circuit-breaker gap-through risk. In `intraday_loss_mode="capped_and_gapped"` (`compute_capped_gapped_intraday_losses`), intraday sleeves (`nifty_trend_5m`, `eq_statarb_15m`) scale both historical net intraday loss $\ell_{k,u^*(s)}^{\text{intra}}$ and peak-to-trough intraday drawdown $d_{k,u^*(s)}^{\text{peak}}$ (`intraday_max_dd_inr`) by each sleeve’s primary-driver conditional volatility ratio $\gamma_{k,s}$. Whenever the scaled peak drawdown breaches the automated kill-switch limit $L_k^{\text{stop}}$, the stop-out triggers and replaces uncapped loss with the stop limit plus convex regime-scaled gap-through and market-impact slippage:

```math
\tilde{\ell}_{k,s}^{\text{intraday}} = \begin{cases}
L_k^{\text{stop}} + \Delta_{\text{slip},k}\bigl(R_s, w_k^{\text{ref}}\bigr), & \text{if } \gamma_{k,s}\mspace{3mu} d_{k,u^{\ast}(s)}^{\text{peak}} \ge L_k^{\text{stop}}, \\
\gamma_{k,s}\mspace{3mu} \ell_{k,u^{\ast}(s)}^{\text{intra}}, & \text{otherwise.}
\end{cases}
```

**(2.1.14)**

Deterministic stress scenarios $q \in \mathcal{Q}$ likewise populate non-zero intraday stop-out losses rather than assuming zero intraday damage during macro shocks.

`[Established result]` For nonlinear derivatives (`nifty_opt_carry_1d` short strangle + defined long OTM wings), local Delta-Normal or Delta–Gamma–Vega Taylor approximations break down under joint spot drops and implied-volatility spikes. `pricing.py` (`revalue_positions_under_shocks`) performs **full Black–Scholes / Black–76 revaluation** across every scenario $s$:

```math
\Delta P_{i,s} = V_{\text{BS}}\bigl(S_s, K_i, \tau_i - \Delta t, r_s, \sigma_{i,s}^{\text{IV}}\bigr) - V_{\text{BS}}\bigl(S_{t_0}, K_i, \tau_i, r_{t_0}, \sigma_{i,t_0}^{\text{IV}}\bigr),
```

**(2.1.15)**

retaining analytical Greeks strictly as a Gate A diagnostic against finite-difference perturbations.

#### 2.1.7 Coherent Tail Risk ($\text{VaR}_\alpha$, Rockafellar–Uryasev $\text{ES}_\alpha$) & Competing Approaches

`[Established result]` Over discrete FHS scenarios $s = 1, \dots, S_{\text{FHS}}$ with normalized probabilities $p_s$ ($\sum_s p_s = 1$), $\text{VaR}_\alpha$ ($\alpha_{\text{VaR}} = 0.99$) and coherent Expected Shortfall $\text{ES}_\alpha$ ($\alpha_{\text{ES}} = 0.975$) are computed via the discrete Rockafellar–Uryasev (2000) representation (`compute_weighted_var_es` in `risk.py`):

```math
\widehat{\text{VaR}}_\alpha(w) = \inf\left\lbrace z \in \mathbb{R} : \sum_{s : \ell_s(w) \le z} p_s \ge \alpha \right\rbrace, \qquad \widehat{\text{ES}}_\alpha(w) = \min_{\zeta \in \mathbb{R}} \left\lbrace \zeta + \frac{1}{1-\alpha}\sum_{s=1}^{S_{\text{FHS}}} p_s \max\bigl(\ell_s(w) - \zeta,\mspace{3mu} 0\bigr) \right\rbrace.
```

**(2.1.16)**

Unlike $\text{VaR}_\alpha$, $\text{ES}_\alpha$ satisfies all four Artzner et al. (1999) coherence axioms (monotonicity, translation invariance, positive homogeneity, and subadditivity) and is convex in $w$, making it directly embeddable inside convex optimization. Pure Peaks-Over-Threshold Generalized Pareto (POT-GPD) tail extrapolation is intentionally excluded from the core optimizer due to high shape-parameter ($\hat{\xi}$) variance and exceedance-clustering sensitivity on finite windows, and is retained strictly as an MRM diagnostic (`evt_tail_diagnostic`, $N_u \ge 10$) and competing benchmark in Q5.

#### 2.1.8 Q1 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | (A-01) Black–Scholes/Black–76 with scenario IV shifts approximates option revaluation; (A-02) Common-date FHS blocks + ESS-damped EP capture cross-driver dependence without unstable high-dimensional copulas; (A-05) Daily EOD + capped-and-gapped intraday split approximates high-frequency path risk; (A-08) 5-minute BNS bipower variation separates continuous diffusive variance from finite-activity jumps when intraday bars are clean. |
| **Key Limitations** | Parametric BS revaluation omits full multi-expiry volatility surface deformations (skew/curvature/term-structure twists); FHS is bounded by historical shock support; EWMA ($\lambda = 0.94$) can lag abrupt single-day jump regimes; high-frequency bid–ask bounce can bias 1-minute $\text{BPV}_t$ downward if unstaggered. |
| **Failure Modes** | (1) Unprecedented macro/contagion break outside historical residual support; (2) Stale global exchange quotes depressing 1d cross-region correlations (Epps attenuation); (3) Circuit-breaker gap-through exceeding assumed intraday stop-out slippage; (4) VRP inversion preceding short-gamma blow-ups when realized variance overtakes implied variance. |
| **Model-Risk Findings** | Zero-breach runs on synthetic data indicate conservative tail buffers rather than live calibration; binary NIFTY-only regime filters miss global macro/rates shocks; pure POT-GPD exhibits high $\hat{\xi}$ dispersion when $N_u$ is small or exceedances cluster. |
| **Remediation Plan** | (1) Enforce deterministic contagion stress floors (`global_rates_fx_contagion`) alongside FHS; (2) Enforce `quote_timestamp_utc` staleness guards, `2d_block_fhs`/`proxy_synced` alignment, and Epps/refresh-time audits; (3) Wire 5-minute (or lag-2 staggered) BNS jump detection, HAR-CJ-IV, and VRP inversion signals into Phase 2 regime and short-vol governance; (4) Upgrade `pricing.py` to an arbitrage-free fitted IV surface in Phase 2 and decouple sub-minute kill-switches into the Phase 1 Intraday Risk Ops daemon. |

---

### 2.2 Q2: Portfolio Construction and Capital Allocation

**Core Question Addressed (Q2):** *How should capital and risk budgets be allocated across strategies to achieve attractive risk-adjusted and compounded returns, while maintaining appropriate protection against severe losses?*

#### 2.2.1 Estimation-Error Maximization & Return Shrinkage ($\omega = 0.35$ vs. Zero-Alpha $\omega = 0$)

`[Established result]` Classical Markowitz Mean–Variance Optimization (MVO) and unconstrained Full Kelly sizing act as **estimation-error maximizers**: multiplying noisy sample expected returns $\hat{\boldsymbol{\mu}}$ by the inverse sample covariance matrix $\hat{\boldsymbol{\Sigma}}^{-1}$ concentrates portfolio weights into the lowest-variance principal components—precisely the directions where finite-sample noise and long-short model misspecification are largest (Fabozzi, Kolm, Pachamanova, & Focardi, 2007; Kolm, Tütüncü, & Fabozzi, 2014; Cetingoz & Lehalle, 2026).

`[Conservative policy assumption]` To prevent fragile alpha forecasts from driving leveraged tail exposure, `allocate.py` shrinks historical causal sleeve expected returns toward zero:

```math
\hat{\mu}_k^{\text{robust}} = \omega \hat{\mu}_k, \qquad \omega \in [0, 1],
```

**(2.2.1)**

with baseline $\omega = 0.35$ (`constrained_saa`) and a mandatory **zero-alpha sensitivity baseline** at $\omega = 0$ (`zero_alpha_saa`). Comparing $\omega = 0.35$ against $\omega = 0$ directly exposes whether capital allocation is driven by genuine risk/liquidity diversification or by noisy return-estimation tilt. For volatility-targeted and Kelly benchmarks, sleeve covariance is stabilized via ridge-regularized structured covariance (`_structured_sleeve_covariance`).

#### 2.2.2 Convex Rockafellar–Uryasev CVaR/ES SAA with Exact $\ell_1$ Turnover Slacks
<a id="eq-2-2-2"></a>
<a id="eq-2-2-3"></a>


`[Established result]` `[Proposed synthesis / innovation]` Optimizing discrete Expected Shortfall directly via nested empirical quantiles introduces non-smooth subgradient kinks that cause solver jitter and convergence failures. Following Rockafellar & Uryasev (2000) and Bruder, Gaussel, Richard, & Roncalli (2013), `solve_convex_ru_cvar_saa` (`allocate.py`) reformulates `constrained_saa` and `zero_alpha_saa` over the expanded decision vector $x = (w, \zeta, z_1, \dots, z_{S_{\text{FHS}}}, \Delta w^+, \Delta w^-)$, where $\zeta \in \mathbb{R}$ is the auxiliary VaR threshold, $z_s \ge 0$ are scenario tail-excess slacks, and $\Delta w^+, \Delta w^- \in \mathbb{R}_+^K$ provide an exact smooth decomposition of $\ell_1$ turnover ($w - w_{t_0^-} = \Delta w^+ - \Delta w^-$):

```math
\begin{aligned}
\max_{w, \zeta, z, \Delta w^+, \Delta w^-} \quad
& \frac{\hat{\boldsymbol{\mu}}_{\text{robust}}^\top w}{V_{\text{NAV}}}
+ \frac{1}{4}\sum_{s=1}^{S_{\text{FHS}}} p_s \ln\mspace{-3mu}\left(\max\mspace{-3mu}\left(\epsilon_{\text{solv}}, 1 - \frac{\ell_s^{LA}(w)}{V_{\text{NAV}}}\right)\right) \\
& - \lambda_{\text{ES}}\frac{1}{V_{\text{NAV}}}\left(\zeta + \frac{1}{1-\alpha_{\text{ES}}}\sum_{s=1}^{S_{\text{FHS}}} p_s z_s\right) \\
& - \kappa \sum_{k=1}^K \bigl(\Delta w_k^+ + \Delta w_k^-\bigr)
- \gamma \lVert w \rVert_2^2
- \lambda_{\text{crowd}}\mspace{3mu}\Psi_{\text{crowd}}(w)
\end{aligned}
```

**(2.2.2)**

subject to the linear epigraph, turnover, and institutional hard risk/operational constraints (`check_hard_constraints` / `compute_constraint_slacks_and_checks`):

```math
\begin{aligned}
z_s &\ge \ell_s^{LA}(w) - \zeta, \qquad z_s \ge 0, \qquad \forall s \in \lbrace1, \dots, S_{\text{FHS}}\rbrace, \\
\zeta + \frac{1}{1 - \alpha_{\text{ES}}}\sum_{s=1}^{S_{\text{FHS}}} p_s z_s &\le B_{\text{ES}}, \\
\max_{q \in \mathcal{Q}} L_q^{LA}(w) &\le B_{\text{stress}}, \qquad \text{Margin}(w) \le B_{\text{margin}}, \\
\sum_{k=1}^K w_k &\le L_{\max}, \qquad 0 \le w_k \le w_{\max}, \\
\max_{i=1,\dots,N} T_i^{\text{eff}}(w) &\le T_{\max}, \\
w - w_{t_0^-} &= \Delta w^+ - \Delta w^-, \qquad \Delta w^+, \Delta w^- \ge 0, \\
\sum_{k=1}^K \bigl(\Delta w_k^+ + \Delta w_k^-\bigr) &\le \tau_{\max}.
\end{aligned}
```

**(2.2.3)**

`[Proposed synthesis / innovation]` Because nonlinear market impact in $\ell_s^{LA}(w)$ is super-homogeneous ($1 + \beta_i > 1$), `allocate_portfolio` executes a **two-pass sequential anchor refresh** (`_build_la_surrogate`) around the continuous candidate solution so local liquidity-adjusted loss and liquidation-horizon surrogates remain tightly calibrated at the optimum, followed by a deterministic feasibility projection fallback (`_project_to_feasible_set`), integer lot rounding (`round_weights_to_lots`), and mandatory post-rounding constraint verification (`feasible_raw`, `feasible_rounded`).

#### 2.2.3 Solvency-Guarded Downside Log-Growth, $\ell_2$ Concentration & Minimum-Torsion $\text{ENB}_{\text{MT}}$

`[Established result]` `[Proposed synthesis / innovation]` Including the concave log-growth term aligns portfolio sizing with geometric compounding (fractional Kelly) while the solvency floor $\epsilon_{\text{solv}} > 0$ prevents numerical singularities on extreme stress draws. Quadratic regularization $\gamma \lVert w\rVert_2^2$ curbs corner allocations, while the crowding penalty $\Psi_{\text{crowd}}(w)$ targets **correlation-normalized Minimum-Torsion Effective Number of Bets ($\text{ENB}_{\text{MT}}$)** (`compute_effective_number_of_bets` in `risk.py`; Meucci, Santangelo, & Deguest, 2015). Given the sleeve covariance matrix $\boldsymbol{\Sigma}$ and the Minimum-Torsion linear transformation matrix $\mathbf{T}_{\text{MT}}$ that orthogonalizes risk drivers while minimizing tracking-error distortion from the original sleeves, the uncorrelated risk-factor probability distribution $p_j^{\text{MT}}$ and effective bet count are:

```math
p_j^{\text{MT}}(w) = \frac{\bigl[(\mathbf{T}_{\text{MT}}^{-\top} w)_j\bigr]^2 \mathrm{Var}\bigl((\mathbf{T}_{\text{MT}} \mathbf{R})_j\bigr)}{w^\top \boldsymbol{\Sigma} w}, \qquad \text{ENB}_{\text{MT}}(w) = \exp\mspace{-3mu}\left(-\sum_{j=1}^K p_j^{\text{MT}}(w) \ln p_j^{\text{MT}}(w)\right) \in [1, K].
```

**(2.2.4)**

#### 2.2.4 Exact Boundary-Atom Euler ES Attribution, Factor/Hedge Exposure & Constraint Condensation

`[Established result]` Because market loss $\ell_s^M(w)$ is positively homogeneous of degree 1 in $w$, Euler’s Homogeneous Function Theorem guarantees full additive risk decomposition across sleeves (Tasche, 2008; Roncalli, 2013; McNeil et al., 2015). In discrete scenario distributions where a boundary scenario $s^*$ straddles $\widehat{\text{VaR}}_\alpha^M(w)$, `compute_euler_es_contributions` (`risk.py`) allocates the exact fractional boundary-atom mass so the Euler sum reconciles identically to $\widehat{\text{ES}}_\alpha^M(w)$:

```math
\text{RC}_k^{\text{ES},M}(w) = w_k\mspace{3mu}\mathbb{E}\mspace{-3mu}\left[\ell_{k,s}^M \;\middle|\; \ell_s^M(w) \ge \widehat{\text{VaR}}_\alpha^M(w)\right], \qquad \sum_{k=1}^K \text{RC}_k^{\text{ES},M}(w) = \widehat{\text{ES}}_\alpha^M(w).
```

**(2.2.5)**

Because nonlinear market impact breaks degree-1 homogeneity for $\ell_s^{LA}(w)$, `risk.py` complements exact market-ES Euler attribution with **marginal liquidity-adjusted ES** (`marginal_es_la_inr`), **principal-factor and leave-one-out hedge exposure diagnostics** (`compute_factor_and_hedging_exposure`, distinguishing performance sleeves from hedging sleeves), and **heuristic constraint-condensation scoring** (`compute_constraint_condensation_metrics`), which flags when binding operational caps force risk to condense onto a small subset of sleeves or eigen-factors.

#### 2.2.5 Damped Constrained ES Risk Budgeting, Bound-Induced Drift & Benchmark Comparators

`[Established result]` `[Proposed synthesis / innovation]` To benchmark `constrained_saa` and `zero_alpha_saa` against institutional risk-based and heuristic allocation rules on identical zero-look-ahead windows, `allocate.py` implements six comparators:

1. **`constrained_saa` ($\omega = 0.35$):** Primary convex RU-CVaR/ES shrunk-return SAA.
2. **`zero_alpha_saa` ($\omega = 0$):** Pure risk/liquidity-driven SAA without alpha forecasts.
3. **`es_risk_budget` (Damped Constrained ES Risk Budgeting):** Adapted from Richard & Roncalli (2019) and Roncalli (2013), solves for target risk-budget shares $b_k > 0$ ($\sum_k b_k = 1$) via damped multiplicative updates with bound/leverage projection (`solve_constrained_es_risk_budget`):

```math
\text{RC}_k^{\text{ES},M}(w) = b_k\mspace{3mu} \widehat{\text{ES}}_\alpha^M(w), \qquad \sum_{k=1}^K b_k = 1, \quad b_k > 0.
```

**(2.2.6)**

Because hard leverage, margin, and single-sleeve caps prevent exact risk-budget equality, `allocate.py` explicitly tracks both market ES budget drift (`risk_budget_max_gap`) and liquidity-adjusted tail-share drift (`risk_budget_la_max_gap` via `compute_la_risk_budget_tracking`) alongside active limit flags (`binding_constraints`).

4. **`vol_targeted`:** Inverse-volatility weighting scaled to target annualized portfolio volatility using ridge-regularized covariance.
5. **`equal_capital` ($1/K$):** Naive equal-capital benchmark (DeMiguel et al., 2009).
6. **`unconstrained_kelly`:** Unregularized full-Kelly benchmark illustrating estimation-error blow-up out of sample.

Negatively skewed short-volatility carry sleeves (`nifty_opt_carry_1d`) are protected **ex-ante** via defined long-gamma OTM wings and hard stress/margin caps rather than relying on ex-post stop-outs.

#### 2.2.6 Q2 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | **(A-04)** Shrunk causal expected returns ($\omega = 0.35$) and two-pass local liquidity-adjusted surrogates approximate true expected net growth and tail risk; sleeve positions scale linearly with $w_k$ up to discrete integer lot rounding. |
| **Key Limitations** | Single-period Sample-Average Approximation (SAA) omits multi-period dynamic programming (Hamilton–Jacobi–Bellman) execution trajectories; `scipy.optimize` SLSQP scales smoothly for $K \le 15$ sleeves but degrades in speed and numerical precision at $K \ge 30$ with dense scenario epigraphs. |
| **Failure Modes** | (1) Alpha overfitting and estimation-error maximization when $\omega$ is set too high; (2) Bound-induced risk-budget drift and constraint condensation when multiple hard operational caps bind simultaneously; (3) Pro-cyclical turnover whipsaws if re-optimized unconstrained during market dislocations. |
| **Model-Risk Findings** | Unconstrained Full Kelly and Markowitz MVO exhibit severe out-of-sample weight instability; volatility-only Equal Risk Contribution (ERC) is blind to short-option negative skewness; post-rounding feasibility can fail near tight margin or ES boundaries without explicit verification. |
| **Remediation Plan** | (1) Mandate $\omega = 0$ (`zero_alpha_saa`) parallel audits and sensitivity grids over $(\omega, \lambda_{\text{ES}})$; (2) Enforce deterministic feasibility projection (`_project_to_feasible_set`) and post-rounding constraint verification (`feasible_rounded`); (3) Couple Q2 exposure caps to the Q4 4-state hysteresis governance machine; (4) Migrate `solve_convex_ru_cvar_saa` to a dedicated conic SOCP/MILP backend (e.g., MOSEK/CLARABEL via CVXPY) in Phase 2. |

---

### 2.3 Q3: Liquidity-Aware Risk Modelling

**Core Question Addressed (Q3):** *How should liquidity risk be incorporated into portfolio risk measurement and capital allocation, particularly under stressed market conditions? The framework should consider the interaction between market liquidity, position sizes, liquidation horizons, execution costs and the potential amplification of portfolio losses during periods of market dislocation.*

#### 2.3.1 Regime-Coupled Liquidity Parameters & Exogenous/Endogenous Liquidation Fraction ($\psi_s$)

`[Established result]` `[Empirical estimate]` Standard market-risk models evaluate portfolio losses under frictionless mark-to-market assumptions, implicitly treating asset liquidity as infinite and independent of market drawdowns. In reality, market liquidity and funding liquidity are tightly coupled: during dislocations, bid–ask spreads widen, Average Daily Volume (ADV) contracts, participation caps tighten, and price impact escalates precisely when leveraged portfolios face margin calls or forced de-risking (Brunnermeier & Pedersen, 2009; Meucci, 2012; Roncalli et al., 2021).

To capture this joint dependence without requiring intractable tick-level limit-order-book (LOB) simulation, `evaluate_liquidity_and_loss` (`liquidity.py`) enforces strict point-in-time snapshot filtering (`timestamp <= as_of`) on `positions`, `liquidity`, and `market_state`, aggregates net holdings across sleeves as $Q_{i,t_0}(w) = \sum_{k=1}^K w_k q_{k,i,t_0}$, and segregates **option liquidity buckets** (`NIFTY_OPT_ATM`, `NIFTY_OPT_WING`) from underlying futures (`NIFTY_FUT`) and cash-equity (`EQ_LIQ`) buckets. For each instrument $i \in \lbrace1, \dots, N\rbrace$ in scenario $s \in \lbrace1, \dots, S\rbrace$ with regime state $R_s$, liquidity parameters scale via regime-coupled multiplicative stress factors $(m_s, m_v, m_p, m_\eta)$ (equal to unity in calm states and adverse in stressed states):

```math
\text{spread}_{i,s} = m_s(R_s)\mspace{3mu}\text{spread}_{i,t_0}, \qquad A_{i,s} = \frac{A_{i,t_0}}{m_v(R_s)}, \qquad p_{i,s} = \frac{p_{i,t_0}}{m_p(R_s)}, \qquad \eta_{i,s}^{\text{eff}} = m_\eta(R_s)\mspace{3mu}\eta_{i,t_0}.
```

**(2.3.1)**

`[Proposed synthesis / innovation]` Following Meucci’s (2012) distinction between exogenous market illiquidity and endogenous funding-driven unwinds, the scenario liquidation fraction $\psi_s \in [0, 1]$ combines an exogenous baseline/scenario forced liquidation (`forced_liq_frac`) with an endogenous severe-loss amplification trigger whenever portfolio market loss $\ell_s^M(w)$ breaches a stress threshold:

```math
\psi_s\bigl(R_s, \ell_s^M(w)\bigr) = \mathrm{clip}\mspace{-3mu}\Bigl(\psi_s^{\text{exog}}(R_s) + \psi^{\text{endog}}\bigl(\ell_s^M(w)\bigr),\; 0,\; 1\Bigr), \qquad \text{Notional}_{i,s}^{\text{liq}}(w) = \psi_s \cdot \bigl\lvert Q_{i,t_0}(w)\bigr\rvert\mspace{3mu} m_i\mspace{3mu} P_{i,t_0}.
```

**(2.3.2)**

In benign or positive-P&L scenarios, $\psi_s$ remains low (reflecting routine rebalancing), whereas in severe drawdown or deterministic liquidity-freeze scenarios, $\psi_s$ escalates toward $1$, activating full stressed execution and horizon costs.

#### 2.3.2 Mode-Coupled Cross-Impact ($q_{i,s}^{\text{eff}}$) & Shared-Mode Liquidation Queues ($T_{i,s}^{\text{eff}}$)

`[Established result]` `[Empirical estimate]` In single-instrument execution theory (Almgren & Chriss, 2001; Lehalle & Laruelle, 2018; Roncalli et al., 2021), the temporary execution cost of liquidating $\text{Notional}_{i,s}^{\text{liq}}(w)$ obeys a split-invariant half-spread plus concave power-law/square-root market impact ($\beta_i \in [0.5, 1.0]$). However, at institutional scale (**INR 800+ Crores**), simultaneously unwinding NIFTY futures, short-strangle options, long-gamma wings, and correlated cash equities hits the same underlying market risk mode. Diagonal per-instrument impact models systematically understate joint liquidation costs and exit queues (Mastromatteo, Benzaquen, Eisler, & Bouchaud, 2017; Bouchaud, Bonart, Donier, & Gould, 2018).

`[Proposed synthesis / innovation]` In `cross_impact_mode="mode_coupled"`, `liquidity.py` maps each instrument $i$ to an underlying liquidity/risk mode $m(i)$ (e.g., `NIFTY_FUT`, `NIFTY_OPT_ATM`, and `NIFTY_OPT_WING` mapped to `NIFTY_EQ_MODE`; `EQ_LIQ` mapped to `INDIA_EQ_MODE`) and computes a dimensionless **effective spillover participation rate** $q_{i,s}^{\text{eff}}(w)$ incorporating within-mode ($\rho_{\text{within}} = 0.35$) and cross-mode ($\rho_{\text{cross}} = 0.15$) co-liquidation pressure:

```math
q_{i,s}^{\text{eff}}(w) = \min\mspace{-3mu}\left(10.0,\; \frac{\text{Notional}_{i,s}^{\text{liq}}(w)}{A_{i,s}} + \rho_{\text{within}}\frac{\sum_{j \in m(i),\mspace{3mu} j \ne i} \text{Notional}_{j,s}^{\text{liq}}(w)}{\sum_{j \in m(i)} A_{j,s}} + \sum_{m' \ne m(i)} \rho_{\text{cross}}\frac{\sum_{j \in m'} \text{Notional}_{j,s}^{\text{liq}}(w)}{\sum_{j \in m'} A_{j,s}}\right).
```

**(2.3.3)**

Similarly, the standalone per-instrument liquidation horizon $T_{i,s}(w)$ is floored by the aggregate shared-mode liquidation queue to form the **effective liquidation horizon** $T_{i,s}^{\text{eff}}(w)$ (in trading days):

```math
T_{i,s}(w) = \max\mspace{-3mu}\left(h_i^{\min},\; \frac{\text{Notional}_{i,s}^{\text{liq}}(w)}{p_{i,s}\mspace{3mu} A_{i,s}}\right), \qquad T_{i,s}^{\text{eff}}(w) = \max\mspace{-3mu}\left(T_{i,s}(w),\; \frac{\sum_{j \in m(i)} \text{Notional}_{j,s}^{\text{liq}}(w)}{\sum_{j \in m(i)} p_{j,s}\mspace{3mu} A_{j,s}}\right),
```

**(2.3.4)**

where $h_i^{\min}$ is the minimum orderly exit floor. Total per-instrument execution cost in scenario $s$ is then:

```math
C_{i,s}(w) = \text{Notional}_{i,s}^{\text{liq}}(w)\left[\frac{\text{spread}_{i,s}}{2} + m_{\eta,s}\mspace{3mu}\eta_{i,s}\mspace{3mu}\sigma_{i,s}\bigl(q_{i,s}^{\text{eff}}(w)\bigr)^{\beta_i}\right],
```

**(2.3.5)**

with the incremental cross-impact surcharge above diagonal execution logged explicitly in `scenario_cross_impact_surcharge_inr`.

#### 2.3.3 Super-Diffusive / Autocorrelated Multi-Day Exit Drift ($\Phi_{\text{exit}}$) & Joint Loss $\ell_s^{LA}(w)$

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` Whenever $T_{i,s}^{\text{eff}}(w) > 1$ day, the portfolio remains exposed to unhedged adverse price drift across the multi-day exit window. Baseline Brownian scaling ($\sqrt{\max(T_{i,s}^{\text{eff}}, 1)} - 1$) underprices clustered jump losses and autocorrelated crisis cascades. In `horizon_drift_mode="autocorr_superdiffusive"`, `liquidity.py` scales multi-day exit drift via a regime-dependent Hurst exponent $H_s$ and lag-1 loss autocorrelation $\rho_s$:

```math
\Phi_{\text{exit}}\bigl(T_{i,s}^{\text{eff}}; H_s, \rho_s\bigr) = \max\mspace{-3mu}\left(0,\; \max\bigl(T_{i,s}^{\text{eff}}, 1\bigr)^{H_s}\sqrt{1 + 2\rho_s\mspace{-3mu}\left(1 - \frac{1}{\max\bigl(T_{i,s}^{\text{eff}}, 1\bigr)}\right)} - 1\right),
```

**(2.3.6)**

which reduces identically to Brownian scaling in calm states where $(H_{\text{calm}}, \rho_{\text{calm}}) = (0.50, 0.0)$ and amplifies exit drift in stressed regimes where $(H_{\text{stress}}, \rho_{\text{stress}}) = (0.65, 0.25)$.

Combining market loss $\ell_s^M(w)$ from Eq. [(2.1.2)](#eq-2-1-2), mode-coupled execution cost $C_{i,s}(w)$, and multi-day exit drift yields the **joint liquidity-adjusted scenario loss**:

```math
\ell_s^{LA}(w) = \ell_s^{M}(w) + \sum_{i=1}^N C_{i,s}(w) + \sum_{i=1}^N \Phi_{\text{exit}}\bigl(T_{i,s}^{\text{eff}}; H_s, \rho_s\bigr)\cdot \max\mspace{-3mu}\bigl(0,\mspace{3mu} \ell_{i,s}^{\text{EOD}}(w)\bigr).
```

**(2.3.7)**

Crucially, $\ell_s^{LA}(w)$ feeds directly into $\widehat{\text{ES}}_{97.5\char37}^{LA}(w)$ inside the convex SAA objective and hard risk constraints (Eqs. [(2.2.2)](#eq-2-2-2)–[(2.2.3)](#eq-2-2-3)), avoiding Meucci’s (2012) trap of optimizing on frictionless market loss and checking liquidity only post-hoc.

#### 2.3.4 Liquidity Score, Portfolio Time-to-Liquidation ($LT_s$), Liquidation Ratios ($LR_s$) & Near-Extreme Crowding

`[Established result]` `[Proposed synthesis / innovation]` To provide transparent institutional reporting (`liquidity_cost_breakdown.csv` and `factor_and_liquidity_attribution.csv`), `liquidity.py` and `risk.py` compute four complementary liquidity diagnostics alongside $\widehat{\text{ES}}_{97.5\char37}^{LA}(w)$:

* **Meucci’s Normalized Liquidity Score ($\text{LS}$):** Measures the fraction of tail risk attributable to pure market moves versus liquidity frictions (approaching $1$ when liquid and falling toward $0$ under severe liquidity amplification):

```math
\text{LS}(w) = \frac{\widehat{\text{ES}}_{97.5\char37}^M(w)}{\widehat{\text{ES}}_{97.5\char37}^{LA}(w)} \in (0, 1].
```

**(2.3.8)**

* **Portfolio Time-to-Liquidation ($LT_s$):** Bottleneck exit horizon across all instruments in scenario $s$, $LT_s(w) = \max_{i=1,\dots,N} T_{i,s}^{\text{eff}}(w)$.
* **Liquidation Ratios ($LR_s(w; h)$):** Fraction of gross portfolio notional liquidatable within $h \in \lbrace1, 3, 5\rbrace$ trading days under stressed participation caps (Roncalli et al., 2021):

```math
LR_s(w; h) = \frac{\sum_{i=1}^N \min\mspace{-3mu}\bigl(\text{Notional}_{i,t_0}(w),\; h\mspace{3mu} p_{i,s}\mspace{3mu} A_{i,s}\bigr)}{\sum_{i=1}^N \text{Notional}_{i,t_0}(w)}.
```

**(2.3.9)**

* **Near-Extreme Tail Crowding (`compute_near_extreme_crowding_metrics`):** Motivated conceptually by order-statistic gap and near-extreme crowding discussions in correlated-extreme literature (Majumdar, Pal, & Schehr, 2020), tracks top-$k$ loss spacing normalized by standard deviation (`top_k_gap_to_std`) and near-extreme tail probability mass (`near_extreme_mass`) to detect when multiple stressed scenarios cluster tightly near the worst-case boundary.

#### 2.3.5 Siloed Multi-Venue Collateral Waterfall & 99th-Percentile Intraday Variation Margin
<a id="eq-2-3-10"></a>


`[Established result]` `[Conservative policy assumption]` Following Brunnermeier & Pedersen (2009) and Roncalli et al. (2021), funding/margin capacity is enforced as a **hard constraint strictly separate from P&L execution costs**. In `funding_mode="multi_venue_waterfall"`, `compute_multi_venue_funding_waterfall` (`liquidity.py`) models institutional multi-venue clearing reality across the siloed venues `NSE_FNO`, `PRIME_EQ`, and `GLOBAL_CCP`, with **zero cross-venue margin netting**:

```math
\text{Margin}_v^{\text{stress}}(w) = \frac{m_{\text{margin},v}^{\text{stress}} \cdot \text{IM}_v(w)}{1 - h_v} + \text{VM}_{99\char37,v}^{\text{intraday}}(w), \qquad \text{Util}_v(w) = \frac{\text{Margin}_v^{\text{stress}}(w)}{B_{\text{margin},v}} \le 1,
```

**(2.3.10)**

where $\text{IM}_v(w)$ is venue initial/SPAN margin, $m_{\text{margin},v}^{\text{stress}} \ge 1$ is the crisis margin hike multiplier, $h_v \in [0, 1)$ is the collateral/FX haircut, and $\text{VM}_{99\char37,v}^{\text{intraday}}(w)$ is the 99th-percentile intraday variation-margin call derived from `ScenarioSet.sleeve_intraday_peak_dd_inr`. Both per-venue utilization (`max_venue_utilization <= 1.0`) and firm-wide margin (`Margin(w) <= B_margin`) are audited before trade approval.

#### 2.3.6 Q3 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | **(A-03)** Regime-coupled spread, ADV contraction, mode-coupled power-law impact ($\beta_i \in [0.5, 1]$), and super-diffusive exit drift ($\Phi_{\text{exit}}$) approximate stressed execution friction without full LOB replay; **(A-07)** Dated NSE contract/margin config (`configs/nse_ops_2026_11_28.json`) serves as an illustrative reference. |
| **Key Limitations** | Reduced-form impact parameters ($\eta_i, \beta_i, \rho_{\text{within}}, \rho_{\text{cross}}$) are not calibrated to live Transaction Cost Analysis (TCA) fill logs in the prototype; omits exchange circuit-breaker trading halts and intraday order-book queue exhaustion. |
| **Failure Modes** | (1) Nonlinear spread blow-out or complete option liquidity vacuum during circuit breakers; (2) Cross-mode crowding exceeding assumed $\rho_{\text{within}} = 0.35$; (3) Siloed CCP collateral trapping when intraday VM calls spike before cross-venue cash transfers clear. |
| **Model-Risk Findings** | Optimizing on $\ell_s^M(w)$ and checking $\text{ES}^{LA}$ post-hoc pushes capital into illiquid high-Sharpe carry sleeves; diagonal impact underprices INR 800+ Cr multi-sleeve unwinds; nonlinear impact breaks exact degree-1 Euler additivity on $\text{ES}^{LA}$. |
| **Remediation Plan** | (1) Embed $\ell_s^{LA}(w)$ and $T_i^{\text{eff}}(w) \le T_{\max}$ directly inside the Q2 convex SAA optimizer; (2) Keep option liquidity buckets separate and enforce siloed multi-venue margin independently; (3) Calibrate impact and exit-drift parameters against live TCA logs and official NSE SPAN circulars in Phases 1–2; (4) Couple Q3 liquidity stress directly into Q4 governance de-risking moderation. |

---

### 2.4 Q4: Dynamic Risk Management

**Core Question Addressed (Q4):** *How should the framework respond to changing market conditions, strategy behaviour, portfolio exposures, liquidity conditions and emerging risk concentrations?*

#### 2.4.1 Decision Hierarchy & Four-State Hysteresis Governance Machine (`Normal -> Caution -> Stress -> Recovery`)

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` Continuously re-optimizing unconstrained portfolio weights every day during a market dislocation triggers severe pro-cyclical fire-sale slippage and noisy threshold chatter. Instead of ad-hoc daily churn, `GovernanceStateTracker`, `step_governance_state`, and `apply_governance_overlay` (`allocate.py`) implement a **causal 4-state hysteresis governance machine** over discrete states $G_t \in \lbrace\text{Normal}, \text{Caution}, \text{Stress}, \text{Recovery}\rbrace$:

```math
\text{Normal} \;\xrightarrow{\text{Caution Streak}}\; \text{Caution} \;\xrightarrow{\text{Immediate Severe Breach}}\; \text{Stress} \;\xrightarrow{\text{Exit-Stress Streak}}\; \text{Recovery} \;\xrightarrow{\text{Exit-Recovery Streak}}\; \text{Normal}, \qquad \text{Caution} \;\xrightarrow{\text{Calm Confirmation}}\; \text{Normal}.
```

**(2.4.1)**

| Governance State | Trigger Condition | Portfolio & Exposure Action |
| --- | --- | --- |
| **`Normal`** | All tail, Q3 liquidity, drift, and concentration metrics within normal operating tolerances. | Standard convex SAA limits, return shrinkage ($\omega = 0.35$), and $\ell_1$ turnover penalties govern scheduled rebalancing. |
| **`Caution`** | Elevated warning triggers persist for `enter_caution_days` confirmation streak. | Tightens single-sleeve weight caps, scales down gross exposure, and flags mandatory Risk Ops review. |
| **`Stress`** | **Immediate (1-step)** escalation on any severe hard breach across tail, liquidity, margin, drift, or concentration. | Freezes all risk increases; trims the highest component-ES contributor first while moderating immediate haircuts under severe illiquidity to avoid fire-sale slippage. |
| **`Recovery`** | Calm observations persist for `exit_stress_days` while in `Stress`; requires `exit_recovery_days` consecutive calm windows to return to `Normal`. | Restores exposure caps gradually in staged steps; mandates post-event review before returning to full `Normal` budgets. |

#### 2.4.2 Four Observable Trigger Classes (Tail, Q3 Liquidity, Strategy P&L Drift, Concentration)

`[Conservative policy assumption]` Every state transition is driven strictly by causal observables (`timestamp <= as_of`) grouped into four orthogonal trigger classes:

1. **Tail & Stress Budget Utilization:** $\widehat{\text{ES}}_{97.5\char37}^{LA}(w) / B_{\text{ES}}$ and worst-case deterministic stress loss $\max_{q \in \mathcal{Q}} L_q^{LA}(w) / B_{\text{stress}}$ (augmented in Phase 2 by BNS jump flags $Z_t > z_{1-\alpha_J}$ and VRP inversion $\text{VRP}_{t_0} \le 0$ from Section 2.1.4).
2. **Q3 Liquidity Stress Coupling:**
   * Elevated bottleneck exit horizon (`max_liq_days` $= \max_s LT_s(w)$ relative to $T_{\max}$),
   * Depressed 1-day liquidation ratio (`min_liq_ratio_1d` $= \min_s LR_s(w; 1)$),
   * Liquidity cost amplification spike (`1.0 - liquidity_score` $= 1 - \widehat{\text{ES}}_{97.5\char37}^M / \widehat{\text{ES}}_{97.5\char37}^{LA}$).
3. **Strategy P&L Drift (`_compute_recent_strategy_drift_ratio`):** Trailing realized P&L drawdown or z-score divergence over causal windows (`<= as_of`) detecting alpha decay or structural strategy breakdown (e.g., stat-arb spread divergence).
4. **Emerging Risk Concentration:** Maximum single-sleeve component ES share ($\max_k \text{RC}_k^{\text{ES},M} / \widehat{\text{ES}}^M$), Minimum-Torsion $\text{ENB}_{\text{MT}}$ collapse, and `condensation_proxy` spikes.

#### 2.4.3 Component-ES Targeted Trimming & Pro-Cyclical Fire-Sale Moderation

`[Proposed synthesis / innovation]` When the governance machine escalates into `Stress`, blanket proportional liquidation across all sleeves is suboptimal because it sells liquid diversifiers alongside illiquid tail-risk drivers. `apply_governance_overlay` (`allocate.py`) applies a **targeted de-risking rule** that prioritizes trimming the highest component-ES contributor $k^* = \arg\max_k \text{RC}_k^{\text{ES},M}(w)$ first, while **moderating single-step execution haircuts** whenever Q3 liquidity is severely strained (`min_liq_ratio_1d < 0.35` or `liquidity_score < 0.60`):

```math
w_t^{\text{gov}} = \bigl(1 - \delta_{\text{trim}}(G_t, \text{LS}_t, LR_{1d,t})\bigr)\mspace{3mu} w_t^{\text{cand}}, \qquad \delta_{\text{trim}}^{\text{illiquid}} < \delta_{\text{trim}}^{\text{liquid}},
```

**(2.4.2)**

so de-risking respects participation caps and avoids self-inflicted fire-sale impact spirals.

#### 2.4.4 Audited Manual Overrides & Asymmetric Recovery Confirmation Streaks

`[Conservative policy assumption]` Purely automated state machines can misread exogenous holiday/expiry calendar anomalies, while unconstrained discretionary overrides invite behavioral bias. `GovernanceStateTracker` supports explicit, time-bounded manual overrides (`manual_override_state`, `override_reason`, `override_expires_at`) persisted into `outputs/governance_history.csv` alongside causal hysteresis streak counters (`stress_streak`, `caution_streak`, `recovery_streak`). Escalation to `Stress` is **fast (1 step)** to preserve solvency, whereas de-escalation through `Recovery` to `Normal` is **asymmetric and slow** (`exit_stress_days` and `exit_recovery_days` consecutive calm windows) to guard against whipsaw re-leveraging during dead-cat bounces.

#### 2.4.5 Greek Overrides in Daily P&L Attribution & Governance

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` Greek overrides are controlled adjustments to option sensitivities ($\Delta, \Gamma, \mathcal{V}, \text{Vanna}, \text{Volga}$) for daily P&L attribution and intraday risk monitoring. They must not silently alter official mark-to-market accounting P&L or the scenario valuation rules in `revalue_positions_under_shocks` (Meyer & Quell, 2011; Morini, 2011).

* **Skew-Adjusted Delta Overrides (`nifty_opt_carry_1d`):** Standard Black–Scholes delta assumes $\partial \sigma_{\text{IV}} / \partial S = 0$. A skew-adjusted sensitivity can better align directional attribution with spot–IV dependence during NIFTY drawdowns (Black, 1976; Cont, 2001).
* **Near-Expiry / Pin-Risk Smoothing:** As `expiry_days` approaches expiration, analytical gamma and delta can spike near strikes. Bounded bump or smoothed Greek overrides can stabilize attribution buckets without changing official valuation.
* **Wing / Illiquid-Strike Overrides:** For OTM protective wings (`NIFTY_OPT_LONG_CE_WING`, `NIFTY_OPT_LONG_PE_WING`) with wide quotes or stale marks, log adjustments separately from core position sensitivities.
* **Strict Non-Overwriting & Dual-Book Rule:** Official daily P&L ($\Delta V$) remains fixed by exchange settlement marks under the conservation law of money (Eq. [(2.1.2)](#eq-2-1-2)). Define each residual against that same official P&L, so replacing the base Greek vector with an overridden vector shifts the explained/unexplained split without changing the total:

```math
\Delta V_{t+1}^{\text{opt}} = \text{P\char38L}_{\text{explained}}\bigl(\mathbf{G}_t^{\text{base}}\bigr) + \varepsilon_{t+1}^{\text{base}} = \text{P\char38L}_{\text{explained}}\bigl(\mathbf{G}_t^{\text{ovr}}\bigr) + \varepsilon_{t+1}^{\text{ovr}}.
```

**(2.4.3)**

```math
\Delta_{\text{ovr},t+1}^{\text{adj}} := \text{P\char38L}_{\text{explained}}\bigl(\mathbf{G}_t^{\text{base}}\bigr) - \text{P\char38L}_{\text{explained}}\bigl(\mathbf{G}_t^{\text{ovr}}\bigr) = \varepsilon_{t+1}^{\text{ovr}} - \varepsilon_{t+1}^{\text{base}}.
```

**(2.4.4)**

Each proposed override should require a documented `reason` and `expires_at` timestamp, with base and overridden attribution books retained side by side for Track A (MRM) review (Meyer & Quell, 2011; Morini, 2011). This provides attribution stability around skew shifts and expiry pin risk while keeping model limitations visible.

#### 2.4.6 Q4 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | Observable daily tail, Q3 liquidity, trailing P&L drift, and concentration triggers provide sufficient lead time to step down portfolio risk without intraday continuous re-optimization. |
| **Key Limitations** | Daily EOD governance state transitions cannot react to sub-hour flash crashes or sudden intraday circuit breakers; fixed hysteresis streak counts may lag structural regime shifts if set too long. |
| **Failure Modes** | (1) Pro-cyclical fire-sale loop if `Stress` haircuts ignore `min_liq_ratio_1d` and `liquidity_score`; (2) Whipsaw turnover chatter if hysteresis confirmation windows are too short; (3) Undocumented discretionary overrides bypassing Risk Ops limits. |
| **Model-Risk Findings** | Naive single-threshold triggers generate excessive turnover in noisy volatile regimes; unmoderated crisis liquidations amplify realized drawdown; strategy drift metrics require strict causal slicing (`<= as_of`) to avoid backtest look-ahead. |
| **Remediation Plan** | (1) Enforce asymmetric hysteresis (1-step `Stress` entry vs. multi-day `Recovery` exit); (2) Moderate single-step `Stress` trims when `min_liq_ratio_1d < 0.35` or `liquidity_score < 0.60`; (3) Log every state transition, trigger reason, and time-bounded override in `governance_history.csv`; (4) Pair daily strategic governance with the decoupled 1-to-5 minute Intraday Risk Ops kill-switch daemon in Phase 1. |

---

### 2.5 Q5: Model Robustness and Validation

**Core Question Addressed (Q5):** *How would you establish that the proposed framework is statistically sound, economically meaningful, resilient to estimation errors and model misspecification, and suitable for deployment with institutional capital?*

`[Established result]` `[Conservative policy assumption]` Following institutional supervisory standards (Federal Reserve SR 11-7 / OCC Bulletin 2011–12) and model-risk theory (Meyer & Quell, 2011; Morini, 2011; Lynch, Hasan, et al., 2019), establishing deployment readiness requires a strict conceptual separation between **model verification** (confirming mathematical, numerical, and software integrity) and **model validation** (challenging model assumptions, empirical calibration, and economic usefulness against reality). Rather than relying on a single in-sample Sharpe ratio or VaR exception count, Q5 structures validation around three supervisory pillars—**conceptual soundness**, **ongoing monitoring & benchmarking**, and **outcomes analysis & backtesting**—while distinguishing **critical assumptions** (whose perturbation alters portfolio decisions materially) from **robust assumptions**.

Furthermore, statistical backtesting strictly separates **absolute model verification** (testing whether forecasts satisfy unconditional coverage, temporal independence, and breach-conditioned tail severity) from **comparative model selection** (ranking competing risk engines via strictly consistent scoring rules).

---

#### 2.5.1 Strict Point-in-Time Causality (`timestamp <= as_of`) & Future-Perturbation Invariance

`[Conservative policy assumption]` Backtest overfitting and subtle look-ahead leakage—such as using full-sample volatility scaling, future regime labels (`regime_true`), or unlagged return shrinkage—invalidate empirical risk validation. Let $\mathcal{D} = \lbrace\mathcal{D}_t\rbrace_{t=1}^T$ denote the complete panel of market states, positions, liquidity snapshots, and strategy P&Ls, and let $\mathcal{M}(\cdot\mspace{3mu};\mspace{3mu} t_0)$ denote any estimation, scenario-generation, risk-evaluation, allocation, or governance operator evaluated at cut-off $t_0$. Every point-in-time routine in `tail_risk_alloc` enforces the causal truncation operator `slice_as_of`:

```math
\mathcal{D}_{\le t_0} := \bigl\lbrace(t, \mathbf{y}_t) \in \mathcal{D} : t \le t_0\bigr\rbrace, \qquad \mathcal{M}\bigl(\mathcal{D}\mspace{3mu};\mspace{3mu} t_0\bigr) \equiv \mathcal{M}\bigl(\mathcal{D}_{\le t_0}\mspace{3mu};\mspace{3mu} t_0\bigr).
```

**(2.5.1)**

To verify zero look-ahead mathematically across every module (`scenarios.py`, `liquidity.py`, `risk.py`, `allocate.py`, `validate.py`), Gates A–C enforce a **future-perturbation invariance test**: for any arbitrary perturbation $\widetilde{\mathcal{D}}_{> t_0}$ applied exclusively to rows with $t > t_0$, all outputs at $t_0$ must satisfy:

```math
\Bigl\|\mathcal{M}\bigl(\mathcal{D}_{\le t_0} \cup \widetilde{\mathcal{D}}_{> t_0}\mspace{3mu};\mspace{3mu} t_0\bigr) - \mathcal{M}\bigl(\mathcal{D}_{\le t_0} \cup \mathcal{D}_{> t_0}\mspace{3mu};\mspace{3mu} t_0\bigr)\Bigr\|_\infty \le 10^{-10}.
```

**(2.5.2)**

This causal boundary holds simultaneously across EWMA/GARCH/GJR/ICA/HAR-RV filters, BNS jump/VRP estimators, 4-pillar global regime z-scores, FHS residual resampling, Entropy Pooling view tilts, return shrinkage ($\omega$), strategy drift ratios, and rolling pseudo-out-of-sample rebalances.

---

#### 2.5.2 VaR Coverage, Markov Independence & Regime-Stratified Diagnostics

`[Established result]` Over a rolling pseudo-out-of-sample horizon $t = 1, \dots, n$, let $L_{t+1} = -\Delta V_{t+1}$ denote the realized one-step portfolio loss and $\widehat{\text{VaR}}_{t,\alpha}^{LA}$ the strictly causal liquidity-adjusted VaR forecast at level $\alpha = 0.99$. Define the ex-post **VaR violation (hit) indicator sequence**:

```math
I_{t+1} := \mathbb{I}_{\lbrace{}L_{t+1} > \widehat{\text{VaR}}_{t,\alpha}^{LA}\rbrace} \in \lbrace0, 1\rbrace, \qquad N_1 := \sum_{t=1}^n I_{t+1}, \qquad \hat{p} := \frac{N_1}{n}, \qquad p_0 := 1 - \alpha.
```

**(2.5.3)**

Under a correctly specified risk model, $\lbrace{}I_{t+1}\rbrace$ follows an i.i.d. $\text{Bernoulli}(p_0)$ process (Christoffersen, 2012; McNeil, Frey, & Embrechts, 2015). `compute_var_coverage_and_independence` (`validate.py`) evaluates two likelihood-ratio tests:

1. **Kupiec Unconditional Coverage Test ($LR_{uc}$):** Tests $H_0^{\text{uc}}: p = p_0$ against $H_1: p \ne p_0$:

```math
LR_{uc} = -2 \ln\mspace{-3mu}\left(\frac{(1 - p_0)^{n - N_1} p_0^{N_1}}{(1 - \hat{p})^{n - N_1} \hat{p}^{N_1}}\right) \;\xrightarrow{d}\; \chi_1^2.
```

**(2.5.4)**

2. **Christoffersen Markov Independence Test ($LR_{ind}$):** Because five consecutive breaches are far more dangerous to institutional solvency than five isolated breaches spread across a year, $LR_{ind}$ tests first-order Markov independence $H_0^{\text{ind}}: \pi_{01} = \pi_{11} = \pi$ using transition counts $n_{ij} = \sum_{t=2}^n \mathbb{I}_{\lbrace{}I_{t-1}=i,\mspace{3mu} I_t=j\rbrace}$ ($i,j \in \lbrace0, 1\rbrace$), with $\hat{\pi}_{01} = n_{01}/(n_{00}+n_{01})$, $\hat{\pi}_{11} = n_{11}/(n_{10}+n_{11})$, and $\hat{\pi} = (n_{01}+n_{11})/(n-1)$:

```math
LR_{ind} = -2 \ln\mspace{-3mu}\left(\frac{(1 - \hat{\pi})^{n_{00}+n_{10}} \hat{\pi}^{n_{01}+n_{11}}}{(1 - \hat{\pi}_{01})^{n_{00}} \hat{\pi}_{01}^{n_{01}} (1 - \hat{\pi}_{11})^{n_{10}} \hat{\pi}_{11}^{n_{11}}}\right) \;\xrightarrow{d}\; \chi_1^2,
```

**(2.5.5)**

yielding the joint conditional coverage statistic $LR_{cc} = LR_{uc} + LR_{ind} \sim \chi_2^2$.

`[Conservative policy assumption]` Aggregate coverage rates can mask dangerous regime-specific under-estimation (e.g., over-conservatism in calm markets offsetting systematic under-coverage during crises). Accordingly, `compute_regime_stratified_backtest_diagnostics` partitions realized hits by causal `regime_obs` $\in \lbrace\text{calm}, \text{stress}\rbrace$ and reports separate violation rates, mean/max realized losses, and forecast VaR/ES levels per regime.

**Honest Interpretation of Zero-Breach Synthetic Outcomes:** `[Synthetic design choice]` On finite synthetic rolling runs (e.g., `seed=42`, `as_of=2024-08-08`), zero VaR violations ($N_1 = 0$ versus $5$ expected at $\alpha = 0.99$ over $500$ steps, yielding $LR_{uc} = 10.049$) reflect **tail conservatism on that realized synthetic path**—not empirical live calibration. In production shadow validation (Phase 3), MRM enforces two-sided calibration discipline so chronic over-conservatism does not silently depress Return on Capital.

---

#### 2.5.3 McNeil–Frey Standardized ES Violation Residuals ($\hat{K}_{t+1}$), Bootstrap & Fissler–Ziegel Joint Scoring

**Matched-Level Requirement and Prototype Limitation:** The VaR and ES forecasts in each McNeil–Frey or Fissler–Ziegel diagnostic must target the same confidence level $\alpha$. The current rolling summaries pair 99% VaR with 97.5% ES, so those pairs do not support valid matched-level ES residual or joint-score interpretation. The current FZ implementation also differs from the jointly consistent score below in both its quantile centering and ES term. Current prototype FZ/McNeil–Frey outputs must not be treated as calibration evidence until the implementation is corrected and the diagnostics are rerun with matched-level forecasts. The 99% VaR coverage tests in Section 2.5.2 remain a separate diagnostic.

`[Established result]` VaR exception counts ignore the *magnitude* of losses beyond the quantile. However, Expected Shortfall is not individually elicitable (Gneiting, 2011; Acerbi & Székely, 2014), meaning standalone ES cannot be ranked via a strictly consistent univariate loss function. Following McNeil, Frey, & Embrechts (2015, Sections 9.3.2–9.3.3) and Fissler & Ziegel (2016), `validate.py` pairs **absolute ES verification** with **jointly elicitable comparative scoring**:

1. **McNeil–Frey Standardized ES Violation Residuals (`compute_mcneil_frey_es_violation_diagnostics`):** Conditioned on VaR exceedances ($I_{t+1} = 1$), define the dimensionless standardized ES violation residual:

```math
\hat{K}_{t+1} := \frac{L_{t+1} - \widehat{\text{ES}}_{t,\alpha}^{LA}}{\max\mspace{-3mu}\bigl(\widehat{\text{ES}}_{t,\alpha}^{LA} - \hat{\mu}_{t+1},\; \epsilon\bigr)}\mspace{3mu} \mathbb{I}_{\lbrace{}L_{t+1} > \widehat{\text{VaR}}_{t,\alpha}^{LA}\rbrace},
```

**(2.5.6)**

where $\epsilon = 10^{-6}$ prevents division by zero. Under correct specification of the tail conditional expectation, $\mathbb{E}[\hat{K}_{t+1} \mid I_{t+1} = 1] = 0$. Because tail breaches are sparse and skewed, `validate.py` avoids parametric normality assumptions and executes a **seeded nonparametric bootstrap** ($B = 2{,}000$ resamples) on the centered active-violation vector $\lbrace\hat{K}_j - \bar{K}_{\text{viol}}\rbrace_{j=1}^{N_1}$ to compute two-sided p-values and $(1 - \alpha_{\text{CI}})$ confidence intervals. Whenever $N_1 = 0$, breach-conditioned statistics remain `NaN` in memory and serialize cleanly to `None` in JSON/CSV summaries (`_nan_to_none`).

2. **Fissler–Ziegel Strictly Consistent Joint $(\text{VaR}, \text{ES})$ Scoring (`compute_es_and_fissler_ziegel_diagnostics`):** Because the pair $(\text{VaR}_\alpha, \text{ES}_\alpha)$ is *jointly elicitable* (Fissler & Ziegel, 2016), competing models are ranked over the full sample $t = 1, \dots, n$ via a strictly consistent joint scoring function $S_{\text{FZ}}(v, e, y)$ evaluated on scale-normalized forecasts $(v_t, e_t, y_t) = (\widehat{\text{VaR}}_t, \widehat{\text{ES}}_t, L_t) / \max(\hat{\sigma}_L, 1)$:

```math
S_{\text{FZ}}(v_t, e_t, y_t) = \bigl(\mathbb{I}_{\lbrace{}y_t > v_t\rbrace} - (1-\alpha)\bigr)(y_t - v_t) + G_2(-e_t)\left(v_t - e_t + \frac{\mathbb{I}_{\lbrace{}y_t > v_t\rbrace}(y_t - v_t)}{1-\alpha}\right) - \mathcal{G}_2(-e_t),
```

**(2.5.7)**

with strictly increasing $G_2(x) = \frac{1}{2}\bigl(1 + e^{-x}\bigr)^{-1}$ and its convex antiderivative $\mathcal{G}_2(x) = \frac{1}{2}\ln(1 + e^x)$. Lower mean Fissler–Ziegel score $\bar{S}_{\text{FZ}} = \frac{1}{n}\sum_{t=1}^n S_{\text{FZ}}(v_t, e_t, y_t)$ identifies superior joint tail forecasts.

---

#### 2.5.4 QRM Section 9.3.4 & Extended Competing Tail-Model Benchmarks (8-Model Rolling Framework)

`[Proposed synthesis / innovation]` Supervisory guidance emphasizes that formal **champion–challenger benchmarking** is one of the most neglected yet highest-value pillars of market-risk validation (Lynch et al., 2019; Meyer & Quell, 2011). On identical causal rolling windows (`timestamp <= as_of`), `run_tail_model_backtest_comparison` and `build_tail_methodology_comparison` (`validate.py`) evaluate **eight competing tail-risk models** side by side without altering the primary optimizer’s weights:

| Model Key | Methodology Class | Core Structural Mechanism | Primary Benchmark Role & Limitation |
| --- | --- | --- | --- |
| `vc_ewma` | Parametric Gaussian + EWMA | $\hat{\mu}_L + z_\alpha \hat{\sigma}_{\text{EWMA}}$ | Fast linear baseline; misses skewness, fat tails, and option convexity. |
| `hs_unconditional` | Unconditional Historical Simulation | Empirical quantile/ES over rolling $W$-day losses | Nonparametric baseline; slow to adapt to volatility regime shifts. |
| `hs_garch_evt` | QRM Sec. 9.3.4 Univariate | GARCH(1,1) loss filter + POT-GPD tail fit | Classic conditional EVT benchmark; omits full option repricing and liquidity costs. |
| `gjr_garch_evt` | Asymmetric Leverage EVT | GJR-GARCH(1,1) (Eq. [(2.1.6)](#eq-2-1-6)) + POT-GPD | Captures leverage asymmetry (Mittnik & Paolella, 2003); higher parameter variance. |
| `regime_ep_tilted` | Regime-Tilted Entropy Pooling | KL-tilted FHS probabilities + joint $\ell_s^{LA}$ | Tests forward-looking stress-regime probability tilts; sensitive to view targets. |
| `factor_ica_garch_evt` | Orthogonal ICA Factor EVT | FastICA factor rotation + univariate GARCH + POT-GPD | Captures independent non-Gaussian factors; rotation/sign instability on short windows. |
| `hs_mgarch_evt` | QRM Sec. 9.3.4 Multivariate | Per-driver GARCH(1,1) + full repricing + $\ell_s^{LA}$ + POT-GPD | Full nonlinear multivariate EVT comparator; higher estimation variance and runtime. |
| `hybrid_fhs_stress_la` | **Champion Architecture** | Common-date EWMA-FHS + deterministic stress + $\ell_s^{LA}$ + 4-state governance | Balances empirical co-movement, full option revaluation, and liquidity coupling. |

---

#### 2.5.5 POT-GPD Tail-Extrapolation Guardrails ($N_u \ge 10$), Threshold Grids, Extremal Index & Epps/Refresh-Time Audits

`[Established result]` `[Conservative policy assumption]` By the Pickands–Balkema–de Haan Theorem (McNeil, Frey, & Embrechts, 2015; Longin, 2017), for a broad class of heavy-tailed distributions, excess losses $Y = (L - u)_+$ above a high threshold $u = Q_q$ converge to a Generalized Pareto Distribution $G_{\xi,\beta}(y) = 1 - (1 + \xi y / \beta)^{-1/\xi}$. Fitting $(\hat{\xi}, \hat{\beta})$ by maximum likelihood on $N_u$ exceedances ($\hat{p}_u = N_u / N$) yields the POT-GPD quantile and Expected Shortfall estimators (`evt_tail_diagnostic`):

```math
\widehat{\text{VaR}}_\alpha^{\text{EVT}} = u + \frac{\hat{\beta}}{\hat{\xi}}\mspace{-3mu}\left[\left(\frac{\hat{p}_u}{1 - \alpha}\right)^{\hat{\xi}} - 1\right], \qquad \widehat{\text{ES}}_\alpha^{\text{EVT}} = \frac{\widehat{\text{VaR}}_\alpha^{\text{EVT}} + \hat{\beta} - \hat{\xi} u}{1 - \hat{\xi}}, \qquad \hat{\xi} < 1.
```

**(2.5.8)**

Because finite-sample POT-GPD exhibits a sharp bias–variance trade-off (too low a threshold biases $\hat{\xi}$; too high a threshold inflates estimation variance; McNeil et al., 2015; Ortobelli et al., 2003) and dependent exceedances cluster under an extremal index $\theta \in [0, 1]$ ($\mathbb{P}(M_n \le u_n(\tau)) \to e^{-\theta\tau}$; Longin, 2017; Majumdar, Pal, & Schehr, 2020), `tail_risk_alloc` keeps POT-GPD **strictly outside optimizer constraints** and enforces four MRM guardrails:

1. **Hard Sample-Size Guard ($N_u \ge 10$):** Below $10$ exceedances, `evt_tail_diagnostic` returns `NaN` for $(\hat{\xi}, \hat{\beta}, \widehat{\text{VaR}}^{\text{EVT}}, \widehat{\text{ES}}^{\text{EVT}})$ while retaining empirical VaR.
2. **Threshold Stability Grid (`evt_threshold_grid_diagnostic`):** Sweeps $q \in \lbrace0.85, 0.90, 0.95\rbrace$ to verify stability of $\hat{\xi}$ across threshold choices.
3. **Bootstrap Dispersion & Effective Exceedances (`compute_evt_bootstrap_uncertainty`, `compute_effective_exceedance_diagnostics`):** Quantifies finite-sample confidence intervals for $\hat{\xi}$ and $\widehat{\text{ES}}^{\text{EVT}}$ alongside lag-1 exceedance autocorrelation, an extremal-index proxy $\hat{\theta}$, and cluster-adjusted effective exceedance count $N'_u \approx \hat{\theta} N_u$.
4. **Asynchronicity / Epps & Intraday Refresh-Time Covariance Audits (`validate.py`):** To detect nonsynchronous global-close contamination before it corrupts cross-asset risk aggregation, `compute_asynchronicity_epps_diagnostic` compares 1-day correlations against 2-day and 5-day overlapping block correlations, flagging any driver pair whose 1-day correlation is attenuated by more than $20\char37$ (`1 - |corr_1d| / |corr_hd| > 0.20`). For irregularly spaced asynchronous intraday ticks across $N$ assets, `compute_refresh_time_covariance` constructs refresh times $\tau(0) = \max_k t_{k,0}$ and $\tau(j) = \max_k \min\lbrace{}t_{k,m} : t_{k,m} > \tau(j-1)\rbrace$ to compute the guaranteed positive-semidefinite synchronized realized covariance (Barndorff-Nielsen et al., 2011):

```math
\widehat{\mathbf{RCov}}^{\text{Sync}} = \sum_{j=1}^M \mathbf{R}_{\tau(j)} \mathbf{R}_{\tau(j)}^\top \succeq \mathbf{0}, \qquad R_{k,\tau(j)} = \ln S_{k,\tau(j)} - \ln S_{k,\tau(j-1)},
```

**(2.5.9)**

complemented by pairwise Hayashi–Yoshida (2005) cumulative overlap covariance (`compute_hayashi_yoshida_covariance`) for discretization-free tick audits.

**Economic Robustness & Estimation-Error Stress Testing:** `[Conservative policy assumption]` Statistical backtests alone cannot verify economic soundness. `validate.py` therefore runs: (i) **multi-method rolling backtests** (`run_multi_method_backtest`) comparing realized CAGR, max drawdown, turnover, and feasibility across all six allocation rules; (ii) **parameter sensitivity grids** (`run_sensitivity_grid`) across shrinkage $\omega \in \lbrace0.0, 0.25, 0.50\rbrace$ and ES penalty $\lambda_{\text{ES}} \in \lbrace1.5, 3.0, 5.0\rbrace$; and (iii) **NAV capacity sweeps** (`run_capacity_sweep`) quantifying how $\widehat{\text{ES}}^{LA}$, Liquidity Score, bottleneck exit horizon $LT$, and margin utilization degrade as capital scales toward INR 800+ Cr.

---

#### 2.5.6 Q5 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | Causal rolling pseudo-out-of-sample evaluation (`timestamp <= as_of`), Fissler–Ziegel joint scoring, McNeil–Frey bootstrap residuals, and Epps/refresh-time diagnostics reliably surface statistical miscalibration, look-ahead leakage, and economic fragility. |
| **Key Limitations** | Finite backtest windows yield low statistical power for 99% VaR / 97.5% ES tests (only ~2.5 breaches expected per year); synthetic data (`seed=42`) validates internal coherence rather than live market calibration; pairwise Hayashi–Yoshida matrices are not guaranteed PSD in high dimensions. |
| **Failure Modes** | (1) Zero-breach backtests masking chronic over-conservatism and Return-on-Capital drag; (2) Aggregate coverage averages hiding severe stress-regime under-coverage; (3) Overfitting hyperparameters to a single historical backtest path; (4) Small-sample POT-GPD $\hat{\xi}$ blow-ups when $N_u < 10$ or exceedances cluster. |
| **Model-Risk Findings** | Zero VaR violations on synthetic OOS paths leave breach-conditioned McNeil–Frey tests unpopulated (`NaN` / `None`), requiring real-history shadow validation; standalone VaR counts fail to rank tail severity across competing models; asynchronous global closes severely attenuate 1-day correlations unless caught by Epps diagnostics. |
| **Remediation Plan** | (1) Enforce strict Track A (Independent MRM) vs. Track B (Risk Ops) separation; (2) Run regime-stratified coverage, Fissler–Ziegel scoring, and 8-model tail benchmarks on 60+ trading days of live shadow data in Phase 3; (3) Keep POT-GPD strictly outside the optimizer behind the $N_u \ge 10$ guard and threshold/bootstrap checks; (4) Use guaranteed-PSD `compute_refresh_time_covariance` whenever synchronized intraday covariance feeds downstream risk matrices. |

---

### 2.6 Q6: Practical Implementation and Scalability

**Core Question Addressed (Q6):** *How would the framework accommodate realistic trading and operational constraints, and scale as additional strategies, instruments and markets are introduced?*

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` A risk and capital-allocation framework that assumes frictionless fractional trading, dense $K \times K$ strategy covariance estimation, or monolithic scenario-and-optimizer loops can appear elegant on paper while failing operationally in live institutional deployment. Q6 bridges mathematical theory to production reliability by embedding discrete trading constraints directly into the allocation boundary, decoupling heavy scenario generation from fast portfolio optimization, and standardizing pluggable onboarding interfaces for new strategies, asset classes, and global venues.

---

#### 2.6.1 Integer Lot Rounding, Post-Rounding Feasibility & Operational Separation of Intraday Controls

`[Conservative policy assumption]` Continuous portfolio weights $w^* \in \mathbb{R}_+^K$ are convenient for convex optimization and Euler attribution, but live derivatives and equity venues execute in discrete exchange contract lots (e.g., NSE NIFTY futures and options lot sizes) or integer share units. Mapping continuous target weights to tradable holdings via `round_weights_to_lots` (`allocate.py`, parameterized by dated exchange specifications in `configs/nse_ops_2026_11_28.json`) enforces discrete lot quantization:

```math
Q_{k,i}^{\text{round}} = L_i \cdot \mathrm{round}\mspace{-3mu}\left(\frac{w_k^*\mspace{3mu} q_{k,i,t_0}}{L_i}\right), \qquad w_k^{\text{round}} = \frac{Q_{k,i}^{\text{round}}}{q_{k,i,t_0}},
```

**(2.6.1)**

where $L_i \in \mathbb{Z}_+$ denotes the minimum contract lot size for instrument $i$. Because discrete rounding near active risk or collateral boundaries can silently push a portfolio over a hard limit, the pipeline executes mandatory **post-rounding feasibility verification** (`feasible_rounded` alongside `feasible_raw` via `check_hard_constraints`) across $\widehat{\text{ES}}_{97.5\char37}^{LA}$, deterministic stress floors, siloed multi-venue margin, gross leverage, $\ell_1$ turnover ($\Delta w^+, \Delta w^-$ via `decompose_turnover`), and liquidation-horizon bounds ($T_{\max}$).

`[Proposed synthesis / innovation]` Consistent with López de Prado’s (2018) separation of signal generation from portfolio sizing (meta-labeling / sizing decoupling), the operational architecture enforces a strict **two-layer clock separation**:

* **Strategic Daily Layer (`tail_risk_alloc`):** Runs on a synchronized daily close-to-close INR clock (`timestamp <= as_of`) with automated pre-run schema and staleness gates (`validate_table_schema`, `quote_timestamp_utc`), governing strategic capital weights, tail-risk budgets, and 4-state hysteresis transitions.
* **Intraday Operational Layer (Production Risk Ops Daemon):** High-frequency sleeves (`nifty_trend_5m`, `eq_statarb_15m`) are governed intraday by a decoupled 1-to-5 minute monitoring service enforcing automated drawdown kill-switches, feed-staleness throttles, crossed-quote circuit breakers, and live intraday variation-margin tracking—preventing sub-minute microstructure noise from destabilizing strategic capital weights.

---

#### 2.6.2 Decoupled Two-Tier Compute Architecture & Conic SOCP/MILP Solver Scaling

`[Established result]` `[Proposed synthesis / innovation]` As strategy count $K$, instrument count $N$, and scenario count $S$ expand, re-running option repricing inside every optimizer iteration or estimating an unstructured $K \times K$ strategy covariance matrix ($\mathcal{O}(K^2)$ parameters and $\mathcal{O}(K^3)$ inversion complexity) becomes both computationally slow and statistically unstable. To preserve sub-second optimization and linear scaling, `tail_risk_alloc` implements a **decoupled two-tier compute architecture**:

| Architectural Tier | Primary Modules | Computational Workload & Parallelism | Scaling Profile |
| --- | --- | --- | --- |
| **Tier 1 (Batch / Heavy)** | `scenarios.py`, `pricing.py` | Generates shared risk-driver scenarios $\mathbf{X} \in \mathbb{R}^{S \times D}$ (EWMA/GARCH/GJR/ICA, ESS-damped EP, deterministic stresses) and evaluates the instrument-level full revaluation matrix $\boldsymbol{\Pi} \in \mathbb{R}^{S \times N}$ once per cut-off $t_0$. | Embarrassingly parallel across instruments $N$ and scenarios $S$ (Meucci, 2005); driver dimension $D \ll K$ stays compact. |
| **Tier 2 (On-the-Fly / Light)** | `liquidity.py`, `risk.py`, `allocate.py` | Aggregates linear currency P&L across $K$ sleeves via matrix-vector products, applies mode-coupled liquidity overlays, computes Euler/marginal attribution, and solves the convex RU-CVaR/ES SAA problem. | Fast repeatable execution for sensitivity grids, capacity sweeps (`nav_override`), and rolling OOS backtests. |

**Conic Solver Migration & Dual Run Modes:** While `scipy.optimize` (`SLSQP`) provides a lean, zero-commercial-dependency prototype solver for $K \le 15$ sleeves, scaling to $K \ge 30$ sleeves and $S \ge 2{,}000$ scenarios with exact Rockafellar–Uryasev epigraph constraints and integer lot constraints requires migrating `solve_convex_ru_cvar_saa` to a dedicated conic **SOCP/MILP backend** (e.g., MOSEK or CLARABEL via CVXPY) in Phase 2. Following Meyer & Quell’s (2011) software robustness principles, the production engine supports both **scheduled automated runs** (immutable versioned code, data, and `run_manifest.json` snapshots with zero manual intervention) and **controlled ad-hoc runs** (what-if stress or capacity sweeps) without allowing unlogged overrides to contaminate official risk books.

---

#### 2.6.3 Universal Strategy Onboarding (`StrategyOnboardingSpec`) & Factor-Space Crowding Control

`[Proposed synthesis / innovation]` To support a growing multi-strategy platform spanning heterogeneous frequencies (5-minute, 15-minute, daily, multi-week) and styles (trend, stat-arb, equity factor, volatility/derivatives), any new sleeve registers through one standardized onboarding contract (`validate_and_onboard_strategy` / `StrategyOnboardingSpec` in `allocate.py`) supplying four mandatory components:

1. **End-of-Day Inventory:** Signed positions mapped to canonical `instrument_id` keys and pricing adapters.
2. **Net Intra-Horizon Currency P&L:** Realized or simulated intra-day trading P&L (net of execution slippage and roll costs) plus peak-to-trough intraday drawdown (`intraday_max_dd_inr`) for non-buy-and-hold sleeves.
3. **Liquidity & Collateral Tags:** Assignment to canonical `liquidity_bucket` tiers, underlying cross-impact risk modes $m(i)$, and clearing `margin_schedule` / venue identifiers.
4. **Operational Metadata:** Native rebalance cadence, capacity cap, base-currency FX tag (`fx_to_base`), and intraday stop/kill-switch limits.

`[Established result]` `[Proposed synthesis / innovation]` As $K$ grows across hierarchical asset and style trees, multiscale correlations can induce extreme-value *freezing* onto shared macro risk factors (Majumdar, Pal, & Schehr, 2020), meaning adding ostensibly distinct strategies can quietly concentrate tail risk into the same underlying factor. Tier 1 avoids dense $K \times K$ estimation by projecting all sleeves onto shared market drivers plus idiosyncratic residuals, while `risk.py` continuously audits **principal-factor / leave-one-out hedge exposure** (`compute_factor_and_hedging_exposure`) and **Minimum-Torsion Effective Number of Bets** ($\text{ENB}_{\text{MT}}$) to flag hidden crowding before capital is allocated.

---

#### 2.6.4 Pluggable Pricing, Liquidity, Margin & Multi-Market FX Adapters
<a id="eq-2-6-2"></a>


`[Proposed synthesis / innovation]` Following Morini’s (2011) model-risk isolation principle, instrument valuation, liquidity mechanics, and clearing rules are abstracted into pluggable adapters so platform expansion never requires rewriting core aggregation or optimization code:

* **Pricing Adapters (`pricing.py`):** New instruments register under modular valuation adapters (`linear`, `bs_call`, `bs_put`, or Phase-2 arbitrage-free fitted IV surfaces and exotic pricers) outputting scenario price changes $\Delta P_{i,s}$.
* **Liquidity Buckets & Margin Adapters (`liquidity.py`):** Spread, ADV, participation cap, and impact parameters attach to asset-class-agnostic liquidity buckets (`NIFTY_FUT`, `EQ_LIQ`, `NIFTY_OPT_ATM`, `NIFTY_OPT_WING`), while collateral rules plug into venue-specific margin adapters (e.g., NSE SPAN/exposure vs. prime-brokerage portfolio margin or global CCP waterfalls) rolling up into firm-wide limits.
* **Multi-Market FX Translation:** Expanding across international geographies treats spot FX rates $\text{FX}_{c(i),s}$ (local currency $c(i)$ to base INR) as shared Tier 1 risk drivers inside the joint scenario matrix, translating foreign-currency P&L coherently under synchronized `timestamp <= as_of` cut-offs:

```math
\Delta V_{i,s}^{\text{base}} = Q_{i,t_0}\Bigl(P_{i,s}^{\text{loc}}\mspace{3mu} \text{FX}_{c(i),s} - P_{i,t_0}^{\text{loc}}\mspace{3mu} \text{FX}_{c(i),t_0}\Bigr).
```

**(2.6.2)**

---

#### 2.6.5 Q6 Assumptions, Limitations, Failure Modes, Model-Risk Findings & Remediation Plan

| Dimension | Critical Assessment & Operational Plan |
| --- | --- |
| **Core Assumptions** | Decoupled Tier 1/Tier 2 compute, standardized 4-table onboarding (`StrategyOnboardingSpec`), pluggable pricing/margin adapters, and synchronized `timestamp <= as_of` cut-offs allow the framework to scale from 4 sleeves to 30+ global multi-asset strategies without structural rewrites. |
| **Key Limitations** | Prototype `scipy.optimize` SLSQP solver is not engineered for large-scale ($K \ge 30$, $S \ge 2{,}000$) mixed-integer lot optimization; `configs/nse_ops_2026_11_28.json` is a dated static reference rather than a live exchange circular feed; live smart order routing (Meucci P9) is intentionally excluded from the daily engine. |
| **Failure Modes** | (1) Post-rounding constraint breaches when discrete contract lots jump across tight margin or ES caps; (2) Aggregate/interaction model risk compounding across linked pricing, liquidity, and vendor data feeds as $K$ and $N$ grow (Meyer & Quell, 2011); (3) Hidden hierarchical factor crowding when new sleeves share latent macro exposures. |
| **Model-Risk Findings** | Complexity without proportional accuracy gain degrades transparency and remediation speed (Lynch & Hasan, Observation 6.2.10); unversioned ad-hoc runs compromise auditability; naive $K \times K$ covariance scaling breaks down rapidly as strategy counts expand. |
| **Remediation Plan** | (1) Enforce mandatory post-rounding feasibility checks (`feasible_rounded`) and immutable versioned snapshots (`run_manifest.json`); (2) Migrate `solve_convex_ru_cvar_saa` to a dedicated conic SOCP/MILP solver (MOSEK/CLARABEL via CVXPY) in Phase 2; (3) Automate exchange circular/margin reconciliation and deploy the decoupled Intraday Risk Ops Daemon in Phase 1; (4) Gate every new strategy onboarding through `validate_and_onboard_strategy` and $\text{ENB}_{\text{MT}}$ / factor-crowding checks. |

---

## 3. Data Inputs and Outputs

### 3.1 Canonical Four-Table Input Schema & Machine-Readable JSON Contract

`[Synthetic design choice]` `[Conservative policy assumption]` To enforce clean separation between data ingestion, risk-engine computation, and downstream allocation, `tail_risk_alloc` standardizes all market, liquidity, inventory, and strategy inputs into four normalized relational tables persisted as CSVs under `data/` (and replicated by production market/broker feeds in Phase 1). Every table carries an explicit business-day `timestamp` key (`datetime64[ns]`, IST EOD date) and is governed by the machine-readable schema contract enforced by `validate_table_schema` (`types.py`):

```json
{
  "schema_version": "1.2.0",
  "generator_module": "src/tail_risk_alloc/generate_data.py",
  "base_currency": "INR",
  "causality_rule": "All estimation, scenario, risk, and allocation routines filter timestamp <= as_of",
  "optional_ablation_flags": {
    "include_tail_jump_co_movement": false,
    "enable_zumbach_asymmetry": false,
    "enable_epps_asynchronous_jitter": false
  },
  "input_tables": {
    "market_state": {
      "primary_key": ["timestamp"],
      "row_granularity": "1 row per trading day (N = n_days)",
      "nullable_columns": []
    },
    "liquidity": {
      "primary_key": ["timestamp", "instrument_id"],
      "row_granularity": "7 instruments per trading day (7 * n_days)",
      "nullable_columns": []
    },
    "positions": {
      "primary_key": ["timestamp", "sleeve_id", "instrument_id"],
      "row_granularity": "7 sleeve-instrument legs per trading day (7 * n_days)",
      "nullable_columns": ["strike", "expiry_days"]
    },
    "strategy_pnl": {
      "primary_key": ["timestamp", "sleeve_id"],
      "row_granularity": "4 sleeves per trading day (4 * n_days)",
      "nullable_columns": []
    }
  },
  "downstream_runtime_tables": {
    "scenarios": {
      "primary_key": ["as_of", "scenario_id"],
      "produced_by": "scenarios.py (FHS + deterministic stress scenarios)"
    },
    "allocation": {
      "primary_key": ["as_of", "method", "sleeve_id"],
      "produced_by": "allocate.py / validate.py (optimization & rolling backtests)"
    }
  }
}
```

#### Table 3.1.1: `market_state.csv` — Primary Key: `(timestamp,)`

| Column | Type | Unit / Domain | Role in Risk Engine |
| --- | --- | --- | --- |
| `timestamp` | `datetime64[ns]` (non-null) | IST EOD date | Business-day observation cut-off (`timestamp <= as_of`). |
| `nifty_spot` | `float64` (non-null) | INR | NIFTY 50 spot index level; primary equity risk driver. |
| `eq_factor_idx` | `float64` (non-null) | Index level | Multi-factor cash-equity benchmark index. |
| `eq_statarb_spread` | `float64` (non-null) | Spread / index | Stationary mean-reverting intraday equity stat-arb spread state. |
| `nifty_iv_atm` | `float64` (non-null) | Annualized decimal | At-the-money NIFTY implied volatility (e.g., `0.14` = 14%). |
| `risk_free_rate` | `float64` (non-null) | Annualized decimal | Continuously compounded INR risk-free rate for BS/Black–76 pricing. |
| `regime_true` | `int64` (non-null) | `{0, 1}` | Latent Markov state (`0 = calm`, `1 = stress`); strictly audit-only, never exposed to estimation or allocation. |
| `regime_obs` | `string` (non-null) | `{'calm', 'stress'}` | Strictly causal observable regime derived from trailing 20-day NIFTY vol vs. expanding 75th percentile (`<= timestamp`). |

(In global `utc_snap` deployments, `market_state` extends with `quote_timestamp_utc` and global macro/rates/FX driver columns, gated by `_enforce_utc_snap_staleness`.)

#### Table 3.1.2: `liquidity.csv` — Primary Key: `(timestamp, instrument_id)`

| Column | Type | Unit / Domain | Role in Risk Engine |
| --- | --- | --- | --- |
| `timestamp` | `datetime64[ns]` (non-null) | IST EOD date | Observation cut-off date. |
| `instrument_id` | `string` (non-null) | Identifier | Canonical instrument key (`NIFTY_FUT_01`, `EQ_STATARB_BASKET`, `EQ_FACTOR_BASKET`, `NIFTY_OPT_SHORT_CE`, `NIFTY_OPT_SHORT_PE`, `NIFTY_OPT_LONG_CE_WING`, `NIFTY_OPT_LONG_PE_WING`). |
| `liquidity_bucket` | `string` (non-null) | Bucket code | Segregated liquidity tier (`NIFTY_FUT`, `EQ_LIQ`, `NIFTY_OPT_ATM`, `NIFTY_OPT_WING`). |
| `spread_bps` | `float64` (non-null) | bps | Full bid–ask spread (widens in stress and $\le 2$ trading days to expiry). |
| `adv_notional_inr` | `float64` (non-null) | INR | Average daily traded notional value (contracts in stress and near expiry). |
| `participation_cap` | `float64` (non-null) | Fraction in `(0, 1]` | Maximum daily ADV participation cap $\rho_i$. |
| `impact_eta` | `float64` (non-null) | Dimensionless | Temporary market-impact coefficient $\eta_i$. |
| `impact_beta` | `float64` (non-null) | Exponent in `[0.5, 1.0]` | Concave power-law market-impact exponent $\beta_i$ (`0.60`–`0.70`). |
| `min_horizon_days` | `float64` (non-null) | Trading days | Minimum orderly liquidation horizon floor $h_i^{\min}$. |

#### Table 3.1.3: `positions.csv` — Primary Key: `(timestamp, sleeve_id, instrument_id)`

| Column | Type | Unit / Domain | Role in Risk Engine |
| --- | --- | --- | --- |
| `timestamp` | `datetime64[ns]` (non-null) | IST EOD date | Inventory snapshot date. |
| `sleeve_id` | `string` (non-null) | Identifier | Strategy sleeve ID (`nifty_trend_5m`, `eq_statarb_15m`, `eq_factor_1d`, `nifty_opt_carry_1d`). |
| `instrument_id` | `string` (non-null) | Identifier | Canonical instrument ID joining to `liquidity.csv`. |
| `asset_class` | `string` (non-null) | `{'equity', 'future', 'option'}` | Asset-class tag for pricing and margin routing. |
| `pricing_adapter` | `string` (non-null) | `{'linear', 'bs_call', 'bs_put'}` | Pluggable valuation adapter invoked during full scenario revaluation. |
| `unit_qty` | `float64` (non-null) | Units / unit sleeve | Signed contract/share quantity per `1.0` unit sleeve allocation (`2.5e7` INR reference scale). |
| `lot_size` | `int64` (non-null) | Contracts / shares | Minimum discrete exchange lot or basket rounding unit $L_i$. |
| `multiplier` | `float64` (non-null) | INR per point | Contract price multiplier $m_i$. |
| `strike` | `float64` (nullable) | INR (`NaN` for linear) | Option strike price $K_i$. |
| `expiry_days` | `float64` (nullable) | Trading days | Remaining trading days in rolling 21-day expiry cycle (`21 -> 1`; `NaN` for equities). |
| `mark_price` | `float64` (non-null) | INR | End-of-day mark-to-market unit price $P_{i,t_0}$. |
| `margin_schedule` | `string` (non-null) | Schedule code | Clearing margin rule (`nse_span_fut`, `nse_span_opt`, `prime_eq`). |

#### Table 3.1.4: `strategy_pnl.csv` — Primary Key: `(timestamp, sleeve_id)`

| Column | Type | Unit / Domain | Role in Risk Engine |
| --- | --- | --- | --- |
| `timestamp` | `datetime64[ns]` (non-null) | IST EOD date | Business-day P&L attribution date. |
| `sleeve_id` | `string` (non-null) | Identifier | Strategy sleeve ID. |
| `frequency` | `string` (non-null) | `{'5m', '15m', '1d'}` | Native strategy execution cadence. |
| `intraday_pnl_inr` | `float64` (non-null) | INR / unit sleeve | Realized intra-horizon trading P&L prior to EOD close (`0.0` for `1d` sleeves). |
| `eod_inventory_pnl_inr` | `float64` (non-null) | INR / unit sleeve | Close-to-close MTM P&L on overnight inventory ($\Delta V$). |
| `trading_cost_inr` | `float64` (non-null) | INR ($\ge 0$) | Daily execution, slippage, and expiry roll-over fees. |
| `net_unit_pnl_inr` | `float64` (non-null) | INR / unit sleeve | Conservation-checked net daily P&L: `intraday_pnl_inr + eod_inventory_pnl_inr - trading_cost_inr`. |
| `intraday_max_dd_inr` | `float64` (non-null) | INR ($\ge 0$) | Peak-to-trough intra-horizon drawdown feeding capped-and-gapped stop-outs and 99% intraday VM. |
| `turnover_notional_inr` | `float64` (non-null) | INR ($\ge 0$) | Gross daily traded notional per unit sleeve. |

---

### 3.2 Ingestion Pipeline, Causality Enforcement & Staleness Gating

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` Every input feed passes through a deterministic four-stage ingestion gate before reaching Tier 1 scenario generation or Tier 2 optimization:

```text
[Raw Feeds: market_state, liquidity, positions, strategy_pnl + configs/nse_ops_2026_11_28.json]
       │
       ▼  Stage 1: Schema & Integrity Gate (`validate_table_schema`)
          • Verify required columns, non-null constraints, finite numerics, primary-key uniqueness
          • Verify positive ADV/spreads/marks and valid option strikes/expiry_days
       │
       ▼  Stage 2: Strict Point-in-Time Causal Cut-Off (`slice_as_of(..., as_of)`)
          • Truncate every table identically to `timestamp <= as_of`
          • Strip audit-only `regime_true` from all estimation/allocation paths
       │
       ▼  Stage 3: Global Alignment & Staleness Gate (`align_global_invariants`)
          • Enforce `quote_timestamp_utc` lag <= `max_staleness_hours` (in `utc_snap` mode)
          • Compute `native_1d`, `utc_snap`, `2d_block_fhs`, or `proxy_synced` increments + local normalization
       │
       ▼  Stage 4: Tier 1 Valuation & Tier 2 Risk/Allocation Execution
          • `scenarios.py` + `pricing.py` -> `ScenarioSet` (FHS + deterministic stresses)
          • `liquidity.py` -> `LiquidityProfile` -> `risk.py` -> `allocate.py` -> `report.py`
```

Any schema violation, missing required column, non-finite price/volatility, or stale/post-cutoff UTC quote raises a hard `SchemaValidationError` and halts automated allocation runs before downstream capital weights can be affected. Reference exchange contract specifications and margin parameters are isolated in versioned JSON (`configs/nse_ops_2026_11_28.json`, dated `2026-11-28`) so exchange circular updates require zero changes to core mathematical modules.

---

### 3.3 Data Output Artifacts, Manifests & Visualization Suite

`[Proposed synthesis / innovation]` Running the end-to-end pipeline (`scripts/run_demo.py` invoking `generate_all_outputs` in `report.py`) writes an immutable, audit-ready suite of decision tables, JSON metadata, and diagnostic charts directly under `outputs/` (never hand-edited):

#### 3.3.1 Notional Scale-Up P&L & Tail-Loss Attribution Waterfall ($1\times$–$8\times$ NAV)

`[Proposed synthesis / innovation]` Frictionless market P&L scales linearly with capital ($\propto m$), whereas square-root/power-law impact ($\propto m^{1+\beta_i}$), mode-coupled cross-impact (`scenario_cross_impact_surcharge_inr`), and super-diffusive multi-day exit drift ($\Phi_{\text{exit}}(T_{i,s}^{\text{eff}})$) grow super-linearly. `report.py` (`_build_notional_scaleup_waterfall`, `_plot_notional_scaleup_waterfall`) exports `outputs/notional_scaleup_waterfall.csv` and `outputs/notional_scaleup_waterfall.png` across configurable notional multipliers 1x, 2x, 4x, and 8x. With the current default base NAV of INR 10 Cr, these represent INR 10 Cr to INR 80 Cr; deployments using a different base NAV scale proportionally.

To preserve strict mathematical reconciliation—avoiding the common pitfall of adding unconditional mean execution cost onto a tail quantile—each notional tier is decomposed on two exact additive bases:

1. **Expected Daily Net P&L Waterfall (INR and bps of scaled NAV):**

```math
\mathbb{E}\bigl[-\ell_s^{LA}(mw)\bigr] = \underbrace{\mathbb{E}\bigl[-\ell_s^{M}(mw)\bigr]}_{\text{Gross Market P\char38L}} - \underbrace{\mathbb{E}\bigl[C_s^{\text{diag}}(mw)\bigr]}_{\text{Spread and Diagonal Impact}} - \underbrace{\mathbb{E}\bigl[C_s^{\text{cross}}(mw)\bigr]}_{\text{Mode Cross-Impact}} - \underbrace{\mathbb{E}\bigl[\ell_s^{\text{horizon}}(mw)\bigr]}_{\text{Multi-Day Exit Drift}}.
```

**(3.3.1)**

2. **Exact Tail-Conditioned $\widehat{\text{ES}}_{97.5\char37}^{LA}$ Attribution Waterfall (INR and percent of scaled NAV):** Using exact normalized Rockafellar–Uryasev fractional boundary-atom weights $q_s^{\text{tail}}(mw)$ ($\sum_s q_s^{\text{tail}}=1$) supported on $\ell_s^{LA}(mw) \ge \widehat{\text{VaR}}_{97.5\char37}^{LA}(mw)$, each waterfall sums to liquidity-adjusted Expected Shortfall:

```math
\widehat{\text{ES}}_{97.5\char37}^{LA}(mw) = \sum_{s=1}^{S_{\text{FHS}}} q_s^{\text{tail}}(mw)\mspace{3mu}\ell_s^{M}(mw) + \sum_{s=1}^{S_{\text{FHS}}} q_s^{\text{tail}}(mw)\mspace{3mu}C_s^{\text{diag}}(mw) + \sum_{s=1}^{S_{\text{FHS}}} q_s^{\text{tail}}(mw)\mspace{3mu}C_s^{\text{cross}}(mw) + \sum_{s=1}^{S_{\text{FHS}}} q_s^{\text{tail}}(mw)\mspace{3mu}\ell_s^{\text{horizon}}(mw).
```

**(3.3.2)**

This attribution remains separate from the siloed multi-venue collateral waterfall (`funding_mode="multi_venue_waterfall"`, Eq. [(2.3.10)](#eq-2-3-10)). The scale-up table reports `margin_utilization`, `max_venue_utilization`, `liquidity_score`, `max_time_to_liq_days`, and `within_es_cap` alongside the P&L decomposition to show where capacity constraints become binding.

#### 3.3.2 Complete Output Artifact Manifest (`outputs/`)

| Artifact File (`outputs/`) | Type | Decision Question & Governance Role |
| --- | --- | --- |
| `run_manifest.json` | JSON | Immutable run metadata (`as_of`, `seed`, config hash, calibration status, Gate/backtest summaries, `_nan_to_none` clean serialization). |
| `allocation_comparison.csv` & `.png` | CSV / PNG | Compares weights, $\widehat{\text{ES}}_{97.5\char37}^{LA}$, stress loss, margin, `intraday_vm_99_inr`, `max_venue_utilization`, $\text{ENB}_{\text{MT}}$, and feasibility across all 6 allocation methods. |
| `notional_scaleup_waterfall.csv` & `.png` *(if `run_scaleup_waterfall=True`)* | CSV / PNG | Exact additive Expected Daily P&L and Tail-Conditioned $\widehat{\text{ES}}_{97.5\char37}^{LA}$ attribution across $1\times$–$8\times$ the configured base NAV, isolating diagonal impact, mode cross-impact, and exit-drift erosion; includes margin utilization, `max_venue_utilization`, `min_lr_1d`, `within_liq_horizon_cap`, and `within_es_cap`. |
| `liquidity_cost_breakdown.csv` & `market_vs_la_es_decomposition.png` | CSV / PNG | Decomposes frictionless market ES vs. mode-coupled execution cost, horizon drift, and $\widehat{\text{ES}}_{97.5\char37}^{LA}$ per instrument/scenario. |
| `factor_and_liquidity_attribution.csv` & `component_es_attribution.png` | CSV / PNG | Reports exact Euler market-ES shares, marginal LA ES, mode cross-impact surcharge, Liquidity Score, $\text{ENB}_{\text{MT}}$, and principal-factor / leave-one-out hedge exposures. |
| `stress_scenarios_table.csv` & `stress_scenario_waterfall.png` | CSV / PNG | Breaks down deterministic stress losses (gap + IV + correlation convergence, liquidity drought, global contagion) into execution cost, cross-impact surcharge, and horizon drift. |
| `loss_distribution_var_es.png` | PNG | Visualizes the full FHS loss density with 99% VaR and 97.5% ES markers. |
| `epps_asynchronicity_diagnostic.csv` *(if sufficient history is available)* | CSV | Audits 1-day vs. 2-day/5-day driver correlation attenuation to flag nonsynchronous-close bias. |
| `rolling_backtest_summary.csv` & `rolling_backtest_var_es.png` | CSV / PNG | Tracks rolling causal OOS realized losses against predicted $\widehat{\text{VaR}}_{99\char37}^{LA}$ and $\widehat{\text{ES}}_{97.5\char37}^{LA}$, Kupiec/Christoffersen, McNeil–Frey, and FZ diagnostics. |
| `governance_history.csv` | CSV | Full audit log of 4-state hysteresis transitions (`Normal -> Caution -> Stress -> Recovery`), active triggers, streaks, and manual overrides. |
| `multi_method_backtest_summary.csv` & `_panel.csv` | CSV | Compares rolling realized CAGR, max drawdown, turnover ($\Delta w^+, \Delta w^-$), and feasibility across all 6 allocation rules. |
| `tail_methodology_comparison.csv` & `tail_model_backtest_comparison.csv` | CSV | Benchmarks 8 competing tail models (`vc_ewma`, `hs_unconditional`, `hs_garch_evt`, `gjr_garch_evt`, `regime_ep_tilted`, `factor_ica_garch_evt`, `hs_mgarch_evt`, `hybrid_fhs_stress_la`) on identical causal windows. |
| `capacity_sweep.csv` | CSV | Evaluates how $\widehat{\text{ES}}^{LA}$, Liquidity Score, $LT$, $LR_{1d/5d}$, and margin utilization scale across NAV multipliers toward INR 800+ Cr. |
| `evt_tail_diagnostic.csv` *(if `write_evt_csv=True`)* | CSV | Separates conditional in-sample EWMA-standardized POT-GPD fits from raw OOS INR fits under the $N_u \ge 10$ guard. |
| `sensitivity_grid.csv` & `.png` *(if `run_sensitivity=True`)* | CSV / PNG | Maps weight stability, $\widehat{\text{ES}}^{LA}$, and feasibility across return shrinkage $\omega \in \lbrace0.0, 0.25, 0.50\rbrace$ and ES penalty $\lambda_{\text{ES}} \in \lbrace1.5, 3.0, 5.0\rbrace$. |

---

## 4. Detailed Model Testing Plan

`[Conservative policy assumption]` Model verification is organized into three automated pytest gates (**Gates A, B, and C**) plus automated synthetic stylized-facts verification in `generate_data.py`. Across the codebase, the verified **29-test domestic core baseline** (`12 + 5 + 12` across `test_gate_a_math.py`, `test_gate_b_slice.py`, and `test_gate_c_validation.py`) expands to **40 automated unit and vertical-slice tests** when global multi-timezone alignment, HAR-RV, 4-pillar continuous Entropy Pooling, capped-and-gapped intraday stop-outs, mode-coupled cross-impact, super-diffusive exit drift, multi-venue collateral waterfalls, Epps/refresh-time covariance, and convex RU-CVaR SAA are enabled (`uv run --project . pytest -v`).

### 4.1 Gate A: Mathematical Coherence, Pricing/Greek & Liquidity Monotonicity Suite (`test_gate_a_math.py`)

Gate A verifies fundamental mathematical identities, sign conventions, and monotonicity before any optimizer is invoked:

| Test Group | Target Modules | Mathematical Verification & Pass Criterion |
| --- | --- | --- |
| **Pricing & Analytical Greeks** | `pricing.py` | Spot drop hurts long delta; IV spike hurts short vega; analytical BS/Black–76 Delta, Gamma, and Vega match central finite differences; static no-butterfly-arbitrage holds across strikes. |
| **Loss Sign & P&L Conservation** | `pricing.py`, `risk.py` | Universal sign convention $L = -\Delta V$; exact reconciliation $\sum_{k,i} \Delta V_{k,i} = \Delta V_{\text{port}}$. |
| **Coherence & Euler Attribution** | `risk.py` | $\widehat{\text{ES}}_\alpha \ge \widehat{\text{VaR}}_\alpha$ across all discrete probability distributions; exact boundary-atom Euler sum satisfies $\sum_{k=1}^K \text{RC}_k^{\text{ES},M}(w) = \widehat{\text{ES}}_\alpha^M(w)$ within machine tolerance. |
| **Liquidity & Cross-Impact Monotonicity** | `liquidity.py` | Higher spread/impact or lower ADV strictly cannot reduce $\ell_s^{LA}(w)$; `mode_coupled` cross-impact surcharges are non-negative; `autocorr_superdiffusive` exit drift reduces identically to Brownian $\sqrt{T} - 1$ when $(H, \rho) = (0.50, 0.0)$ and increases in stress; `multi_venue_waterfall` enforces zero cross-venue netting. |
| **Global Alignment, EP & Stop-Out Guards** | `scenarios.py` | `utc_snap` rejects stale or post-cutoff `quote_timestamp_utc`; `solve_damped_entropy_pooling` enforces $\text{ESS}(q^{\text{safe}}) / S_{\text{FHS}} \ge 0.25$; `compute_capped_gapped_intraday_losses` obeys stop-out monotonicity. |
| **POT-GPD & Crowding Guards** | `scenarios.py`, `risk.py` | `evt_tail_diagnostic` returns `NaN` for GPD parameters when $N_u < 10$ and finite $(\hat{\xi}, \hat{\beta}, \widehat{\text{VaR}}^{\text{EVT}}, \widehat{\text{ES}}^{\text{EVT}})$ when $N_u \ge 10$; lag-1 exceedance clustering and top-$k$ near-extreme crowding metrics return valid bounded outputs. |

### 4.2 Gate B: Vertical Slice, Allocation Feasibility & 4-State Governance Suite (`test_gate_b_slice.py`)

Gate B tests end-to-end integration from raw causal tables through scenario generation, liquidity overlay, convex optimization, lot rounding, and dynamic governance:

* **Six-Method Allocation Feasibility:** Verifies `constrained_saa` ($\omega = 0.35$), `zero_alpha_saa` ($\omega = 0$), `es_risk_budget`, `vol_targeted`, `equal_capital`, and `unconstrained_kelly` execute cleanly, with `check_hard_constraints` verifying ES, stress, margin, leverage, turnover ($\Delta w^+, \Delta w^-$), and liquidation-horizon bounds both pre-rounding (`feasible_raw`) and post-rounding (`feasible_rounded`).
* **Convex RU-CVaR Equivalence & Risk-Budget Drift:** Confirms `solve_convex_ru_cvar_saa` matches exact Rockafellar–Uryasev epigraph bounds without quantile kinks, and verifies `risk_budget_max_gap`, `risk_budget_la_max_gap`, $\text{ENB}_{\text{MT}}$, and `condensation_proxy` outputs.
* **Universal Strategy Onboarding:** Tests `validate_and_onboard_strategy` / `StrategyOnboardingSpec` for schema compliance, base-currency FX translation, and seamless inclusion of newly registered sleeves.
* **4-State Hysteresis & Fire-Sale Moderation:** Verifies `GovernanceStateTracker` / `step_governance_state` transitions (`Normal -> Caution -> Stress -> Recovery`), confirms 1-step escalation to `Stress` on severe tail or Q3 liquidity breaches (`max_liq_days`, `min_liq_ratio_1d`, `1 - liquidity_score`), confirms top component-ES trimming with moderated haircuts under severe illiquidity, and validates audited manual override logging.
* **Zero Look-Ahead Causality (Gate B):** Mutating all rows with `timestamp > as_of` leaves scenario, risk, allocation, strategy drift, and governance outputs invariant within `atol=1e-10`.

### 4.3 Gate C: Statistical Backtesting, Competing Tail Benchmarks & Reporting Suite (`test_gate_c_validation.py`)

Gate C audits ex-post statistical validation, competing tail-risk models, asynchronicity diagnostics, and artifact generation:

* **Rolling OOS Zero Look-Ahead (`test_p10_rolling_backtest_zero_lookahead_future_mutation`):** Confirms `run_rolling_backtest` is strictly invariant to future data mutations beyond each rolling step’s `as_of`.
* **VaR, McNeil–Frey Bootstrap & Fissler–Ziegel Checks:** Verifies Kupiec $LR_{uc}$, Christoffersen $LR_{ind}$, regime-stratified (`calm` vs. `stress`) violation splits, McNeil–Frey standardized ES residuals ($\hat{K}_{t+1}$) with seeded nonparametric bootstrap p-values/CIs (and clean `NaN` $\to$ `None` handling when `n_violations == 0`), and strictly consistent Fissler–Ziegel joint scoring.
* **8-Model Competing Tail Benchmarks:** Verifies causal `garch_norm`, `garch_t`, `garch_gjr`, `compute_factor_ica_garch_volatility`, `compute_har_rv_forecast`, and Entropy Pooling regime tilting across `evaluate_hs_garch_evt`, `evaluate_asymmetric_garch_evt`, `evaluate_regime_ep_tail`, `evaluate_factor_ica_garch_evt`, `evaluate_hs_mgarch_evt`, and `run_tail_model_backtest_comparison`.
* **Epps & Refresh-Time Intraday Covariance Audits:** Confirms `compute_asynchronicity_epps_diagnostic` flags $>20\char37$ 1d-to-2d/5d correlation attenuation and verifies that `compute_refresh_time_covariance` produces a guaranteed positive-semidefinite synchronized realized covariance matrix ($\lambda_{\min}(\widehat{\mathbf{RCov}}^{\text{Sync}}) \ge -10^{-12}$).
* **End-to-End Artifact Export (`test_report_generates_expected_artifacts`):** Confirms `generate_all_outputs` writes all expected CSV tables, PNG charts, and `run_manifest.json` without missing columns or serialization errors.

### 4.4 Synthetic Stylized-Facts Verification (Moses, Noah, Zumbach & Epps Diagnostics)

`[Synthetic design choice]` `[Established result]` Every execution of `generate_data.py` runs `compute_stylized_facts_table` and `compute_regime_nonstationarity_metrics`, writing realized empirical-style diagnostics into `data/data_dictionary.md` to confirm that prototype tests exercise realistic heavy-tailed, clustered, and asymmetric market dynamics rather than trivial i.i.d. Gaussian noise (Cont, 2001; Mandelbrot & Wallis, 1968; Zumbach, 2009; Epps, 1979):

| Stylized-Fact Family | Automated Metric (`generate_data.py`) | Target Pattern | Structural Mechanism Verified |
| --- | --- | --- | --- |
| **Moses Effect (Non-Stationarity & Clustering)** | `mean_calm_spell_days`, `mean_stress_spell_days`, `rolling_var_cv`, `nifty_lag1_sq_return_acf`, `nifty_lag5_sq_return_acf` | Persistent spells; squared-return ACF > 0; linear lag-1 ACF approximately 0 | Persistent 2-state Markov regime (2.66x calm-to-stress vol jump) without trivial return predictability (Cont Facts #1, #6, #8). |
| **Noah Effect (Heavy Tails & Jumps)** | `nifty_unconditional_excess_kurtosis`, `nifty_conditional_resid_excess_kurtosis` | Both > 0, with conditional < unconditional | Student-t (nu = 5) innovations + stress jump overlays preserving residual leptokurtosis after vol normalization (Cont Facts #2, #7). |
| **Zumbach & Leverage Asymmetry** | `nifty_return_skewness`, `spot_iv_leverage_corr`, `zumbach_neg_vs_pos_next_sq_ret_diff` | Skewness < 0; spot-IV corr < 0 (approximately -0.51) | Negative spot-IV correlation (-0.55 calm / -0.72 stress), steeper downside skew, and opt-in Zumbach feedback (Cont Facts #3, #9). |
| **Epps & Crisis Correlation Convergence** | `nifty_factor_corr_calm` vs. `nifty_factor_corr_stress`, `epps_daily_to_5d_corr_ratio`, `intraday_5m_vs_15m_sleeve_corr` | Stress corr (~0.88) > calm corr (~0.65) | Crisis correlation convergence, stat-arb correlation flip (-0.35), and 75-bar U-shaped NSE intraday seasonality. |
| **Market–Liquidity Coupling** | `stress_to_calm_spread_ratio`, `stress_to_calm_adv_ratio` | Spread ratio > 1; ADV ratio < 1 | Simultaneous spread widening, ADV contraction, and expiry-week depth thinning during stress regimes. |

---

## 5. Validation and Implementation Roadmap

### 5.1 Governance Separation: Track A (Independent MRM) vs. Track B (Risk Ops / Trading)

`[Conservative policy assumption]` Following supervisory model-risk governance standards (Meyer & Quell, 2011; Morini, 2011; Rebonato, 2003), independent model challenge is institutionally separated from daily trading and risk operations so model developers never grade their own calibration:

| Governance Dimension | Track A: Independent Model Validation (MRM) | Track B: Operational & Execution Controls (Risk Ops / Trading) |
| --- | --- | --- |
| **Primary Mandate** | Challenge conceptual soundness, statistical calibration, numerical accuracy, and failure modes across Q1–Q6. | Enforce pre-trade/post-trade hard limits, data hygiene gates, multi-venue collateral checks, and escalation rules. |
| **Authority** | Veto power over model deployment; mandates conservatism buffers or stress floors; owns the Model-Risk Register. | Real-time intraday kill-switch and 4-state governance override authority (`Normal -> Caution -> Stress -> Recovery`). |
| **Core Evidence** | Rolling zero-look-ahead backtests, Kupiec/Christoffersen & regime-stratified VaR tests, McNeil–Frey bootstrap ES residuals, Fissler–Ziegel scores, 8-model tail benchmarks, POT-GPD (minimum exceedances `N_u >= 10`) & clustering audits, Epps/refresh-time correlation checks, sensitivity & capacity sweeps. | Automated schema/timestamp/staleness gates (`timestamp <= as_of`, `quote_timestamp_utc`), hard-constraint & post-rounding feasibility checks, multi-venue margin/intraday VM tracking, and audited override logs (`governance_history.csv`). |
| **Cadence** | Pre-deployment certification + quarterly deep-dive re-validation + event-driven post-breach/post-regime-break review. | Daily automated pre-open/post-close runs + 1-to-5 minute Intraday Risk Ops daemon monitoring. |

---

### 5.2 Consolidated Institutional Model-Risk Register

`[Conservative policy assumption]` Synthesizing all six frameworks (Q1–Q6), the table below consolidates the primary model assumptions, failure modes, leading indicators, mitigations, and ownership across the full production stack:

| Model Component | Key Assumption | Failure Mode | Leading Indicator | Conservative Mitigation | Owner & Cadence |
| --- | --- | --- | --- | --- | --- |
| **Global Clock & Alignment** | `utc_snap`, `2d_block_fhs`, and `proxy_synced` neutralize nonsynchronous close bias. | Stale exchange closes depress 1d cross-region correlations (Epps effect) or overnight basis diverges. | `epps_1d_to_5d_corr_ratio < 0.80` or `quote_timestamp_utc` lag breach. | Enforce UTC staleness guard, `2d_block_fhs`/`proxy_synced` alignment & PSD refresh-time covariance. | MRM — Monthly; Risk Ops — Daily |
| **Return Distribution & Global Regime EP** | 4-pillar global state + ESS-damped Entropy Pooling capture multi-asset regime shifts. | Unprecedented macro/contagion break outside historical support or ESS collapse on tight views. | `ep_damping_alpha > 0`, low `ess_ratio`, rising tail-index estimate, or consecutive VaR breaches. | Shannon ESS floor >= 0.25 + deterministic & global contagion stress library (`global_rates_fx_contagion`). | MRM — Monthly & post-breach |
| **Volatility Filter (`ewma` default) & Jump/VRP Extension** | Causal EWMA lambda 0.94 tracks variance; HAR-RV, BNS/HAR-CJ-IV/VRP, and GARCH/GJR/ICA serve as extensions/comparators. | Lagged vol ramp-up on abrupt jump, microstructure noise biasing BPV, or VRP inversion before short-gamma drawdowns. | Realized-to-filtered vol spike > 1.5x, NIFTY jump statistic Z > 2.326, or VRP <= 0. | 5-minute/staggered BNS jump separation + HAR-CJ-IV acceleration pillar + regime-conditioned FHS + 4-state governance escalation. | MRM — Quarterly |
| **Intraday Path & Stop-Out Model** | Capped-and-gapped stop-out + slippage models 5m/15m drawdowns and kill-switches. | Circuit-breaker gap-through or exchange outage exceeds assumed slippage parameters. | Rising `intraday_fhs_stopout_rate` or live TCA stop-out slippage divergence. | Conservative gap/impact slippage buffers, separate `intraday_vm_99_inr` buffer, and decoupled Intraday Risk Ops daemon. | Risk Ops — Intraday; MRM — Quarterly |
| **POT-GPD & Clustering Diagnostics** | Exceedances above threshold `u_q` approximate GPD tail behavior when sample size and persistence allow. | Small exceedance counts (`N_u < 10`), exceedance clustering, or threshold sensitivity. | `N_u < 10`, low extremal-index proxy, or shifting tail-index estimate across thresholds 0.85, 0.90, and 0.95. | Diagnostic/benchmark only (strictly outside optimizer); enforce `N_u >= 10` guard and bootstrap CIs. | MRM — Quarterly |
| **Option Pricing (`pricing.py`)** | Black–Scholes/Black–76 with scenario IV shifts approximates options. | Smile/skew shift, term-structure inversion, or gamma/vega jump beyond diffusive scaling. | Pricing/Greek residual divergence under large spot/IV moves. | Full scenario revaluation + defined long OTM wings + Phase 2 arbitrage-free vol surface. | MRM — Monthly |
| **Cross-Impact & Multi-Venue Funding (`liquidity.py`)** | Mode-coupled cross-impact, super-diffusive exit drift, and siloed venue waterfalls approximate INR 800+ Cr frictions. | Crowded mode unwinds, spread blow-out, or cross-venue collateral trapping during stress. | `scenario_cross_impact_surcharge_inr` spike, `max_venue_utilization > 1.0`, or `max_time_to_liq_days > 3.0`. | Mode-coupled participation, super-diffusive crisis drift, zero cross-venue netting, and `Stress` de-risking. | Risk Ops — Daily; MRM — Quarterly |
| **Strategy P&L & Convex SAA (`allocate.py`)** | Causal P&L inputs, shrunk returns (omega = 0.35), and convex RU-CVaR SAA generalize OOS. | Alpha overfitting, solver jitter, post-rounding breach, or pro-cyclical turnover whipsaws. | Drift breach, high turnover, low `ENB_MT`, or wide omega > 0 vs. omega = 0 gap. | Convex RU-CVaR + `L1` slacks, mandatory omega = 0 check, `feasible_rounded` gate, hysteresis & audited overrides. | Risk Ops — Daily; MRM — Monthly |

---

### 5.3 Four-Phase Production Deployment Roadmap (Weeks 1–11+; INR 150 Cr to INR 800+ Cr)

`[Conservative policy assumption]` `[Proposed synthesis / innovation]` Transitioning from the verified synthetic prototype to live institutional capital at INR 800+ Cr and multi-timezone global venues follows four gated phases with explicit sign-off criteria:

#### Phase 1: Data Connectivity, Real-Time Intraday Risk Ops & Domestic Core (Weeks 1–3 | Tranche 1: INR 150–200 Cr)

* Replace `generate_data.py` with reconciled NSE/broker feeds for equities, index futures, option chains, ADV, and clearing margin schedules under immutable `timestamp <= as_of` and `quote_timestamp_utc` staleness gates.
* Reconcile dated reference parameters (`configs/nse_ops_2026_11_28.json`) against live exchange circulars and lot-size revisions.
* Deploy the decoupled 1-to-5 minute **Intraday Risk Ops Daemon** enforcing automated kill-switches, feed-staleness throttles, crossed-quote circuit breakers, and live intraday variation-margin tracking.
* **Exit Gate:** 100% automated daily schema/staleness pass rate, reconciled EOD/intraday P&L conservation, and live Risk Ops kill-switch drill sign-off.

#### Phase 2: Arbitrage-Free Vol Surface, Jump/VRP Overlay, Cross-Impact TCA & Conic Solver Migration (Weeks 4–6 | Tranche 2: INR 400 Cr)

* Upgrade `pricing.py` from scalar IV shifts to an arbitrage-free fitted implied-volatility surface (level, skew, curvature, and term structure) reconciled daily to exchange settlement marks.
* Onboard 5-minute intraday realized variance, BNS bipower variation (`compute_bns_jump_decomposition`), HAR-CJ-IV, and ex-ante VRP (`compute_har_iv_vrp_state`) as Phase 2 volatility and short-gamma governance signals.
* Calibrate bid–ask spreads, power-law impact ($\eta_i, \beta_i$), mode-coupled cross-impact ($\rho_{\text{within}}, \rho_{\text{cross}}$), and super-diffusive exit-drift parameters ($H_s, \rho_s$) against internal Transaction Cost Analysis (TCA) fill logs, and wire live exchange SPAN/exposure margin schedules into `liquidity.py`.
* Migrate `solve_convex_ru_cvar_saa` from `scipy.optimize` SLSQP to a dedicated conic **SOCP/MILP backend** (e.g., MOSEK or CLARABEL via CVXPY) to guarantee deterministic sub-second convergence across 30+ sleeves and integer lot constraints.
* **Exit Gate:** Option revaluation residuals within MRM tolerance, TCA-calibrated liquidity curves, and conic solver parity verified against Gate A–C tests.

#### Phase 3: Global Multi-Timezone Synchronization, Shadow-Mode Parallel Run & Independent MRM Audit (Weeks 7–10)

* Onboard global cross-asset feeds via synchronized UTC snaps (`utc_snap`) and overlapping 2-day block FHS (`2d_block_fhs`), verifying cross-region correlation integrity via `compute_asynchronicity_epps_diagnostic` and `compute_refresh_time_covariance`.
* Execute the full risk, convex SAA, and 4-state governance pipeline in **read-only shadow mode** alongside existing institutional risk reports for **60 trading days**.
* Complete independent Track A MRM audit covering: (i) two-sided VaR coverage calibration (resolving synthetic zero-breach conservatism so Return on Capital is not depressed), (ii) regime-stratified (`calm` vs. `stress`) violation rates, (iii) McNeil–Frey bootstrap ES residuals and Fissler–Ziegel scores across all 8 competing tail models, (iv) POT-GPD threshold/clustering stability, and (v) siloed multi-venue collateral waterfall stress tests.
* **Exit Gate:** Formal MRM sign-off on the hard ES, stress-loss, margin, and maximum-liquidation-horizon budgets, with zero unresolved high-severity findings in the Model-Risk Register.

#### Phase 4: Full Institutional Capital Ramp (INR 800+ Cr) & Live Governance (Weeks 11+)

* Scale live capital progressively across domestic and global sleeves (0.25x -> 0.50x -> 1.0x target INR 800+ Cr allocation) contingent on realized TCA slippage, multi-venue collateral headroom (`max_venue_utilization <= 1.0`), and 4-state hysteresis stability.
* Mandate a documented post-event review within 48 hours of any `Stress` escalation or time-bounded manual risk-limit override, feeding lessons directly into quarterly MRM re-validation.

### 5.4 Daily Unexplained P&L Tracking for `nifty_opt_carry_1d` (Phase 2 / Lightweight Diagnostic)

`[Proposed synthesis / innovation]` `[Conservative policy assumption]` As a **Phase 2 production deliverable**, with an optional lightweight prototype diagnostic in `pricing.py` / `report.py`, track daily **Hypothetical P&L (HPL) versus Risk-Theoretical / Greek-Explained P&L (RTPL)** for the `nifty_opt_carry_1d` sleeve using strictly causal marks (`timestamp <= as_of`) (McNeil, Frey, & Embrechts, 2015; Meyer & Quell, 2011; Morini, 2011).

For the frozen prior-day `t` option book held across the interval `t` to `t+1`, with contract multipliers `m_i` and signed quantities `Q_{i,t}^{opt}`:

**1. Daily Hypothetical P&L (`HPL`):** Revalue the frozen prior-day positions at actual next-day marks, excluding intraday trade and rebalance churn so pricing and surface fidelity are isolated:

```math
\text{HPL}_{t+1}^{\text{opt}} := \sum_{i \in \mathcal{I}_{\text{opt}}} Q_{i,t}^{\text{opt}}\mspace{3mu} m_i \Bigl(P_{i,t+1}^{\text{opt}} - P_{i,t}^{\text{opt}}\Bigr).
```

**(5.4.1)**

**2. Greek-Explained / Risk-Theoretical P&L (`RTPL`):** Use prior-day Greeks to approximate the frozen-book P&L from realized spot and implied-volatility moves. This local expansion is a diagnostic; its residual captures higher-order effects and omitted risk factors (McNeil, Frey, & Embrechts, 2015):

$$
\text{RTPL}_{t+1}^{\text{opt}} := \sum_{i \in \mathcal{I}_{\text{opt}}} Q_{i,t}^{\text{opt}}\mspace{3mu} m_i \Biggl[\Theta_{i,t}\mspace{3mu}\Delta t + \Delta_{i,t}\mspace{3mu}\Delta S_{t+1} + \tfrac{1}{2}\Gamma_{i,t}\mspace{3mu}(\Delta S_{t+1})^2 + \mathcal{V}_{i,t}\mspace{3mu}\Delta \sigma_{i,t+1}^{\text{IV}} + \text{Vanna}_{i,t}\mspace{3mu}\Delta S_{t+1}\mspace{3mu}\Delta \sigma_{i,t+1}^{\text{IV}} + \tfrac{1}{2}\text{Volga}_{i,t}\mspace{3mu}(\Delta \sigma_{i,t+1}^{\text{IV}})^2\Biggr].
$$

**(5.4.2)**

**3. Unexplained P&L Residual and Threshold Flag:**

$$
\varepsilon_{t+1}^{\text{unexplained}} := \text{HPL}_{t+1}^{\text{opt}} - \text{RTPL}_{t+1}^{\text{opt}},
$$

**(5.4.3)**

$$
\text{Flag}_{t+1}^{\text{unexplained}} := \mathbb{I}\Biggl\lbrace\bigl\lvert\varepsilon_{t+1}^{\text{unexplained}}\bigr\rvert > \max\mspace{-3mu}\Bigl(\tau_{\mathcal{V}}\mspace{3mu} \Delta\sigma_{\text{ref}} \sum_{i \in \mathcal{I}_{\text{opt}}} \bigl\lvert Q_{i,t}^{\text{opt}} m_i \mathcal{V}_{i,t}\bigr\rvert,\; \tau_{\text{notional}} \sum_{i \in \mathcal{I}_{\text{opt}}} \bigl\lvert Q_{i,t}^{\text{opt}} m_i P_{i,t}^{\text{opt}}\bigr\rvert\Bigr)\Biggr\rbrace,
$$

**(5.4.4)**

where `delta_sigma_ref` is the reference daily implied-volatility move used to scale the vega threshold, while `tau_vega` and `tau_notional` are governed multiples of vega P&L and gross option notional, respectively. Persistent flags can identify stale marks, broken strike/expiry feeds, or surface and convexity misspecification and should be reviewed by MRM and Risk Ops.

---

## 6. Conclusion

`[Proposed synthesis / innovation]` Institutional multi-strategy portfolio risk management and capital allocation cannot be solved reliably by stitching together siloed, single-strategy Value-at-Risk (VaR) limits, frictionless mark-to-market optimization, and ad-hoc crisis overrides. Across heterogeneous execution clocks (5-minute intraday trend, 15-minute statistical arbitrage, daily multi-factor equities, and nonlinear index option carry) and institutional notional scales (INR 800+ Crores expanding across global timezones), four structural realities govern survival and long-term geometric compounding:

1. **Common-Horizon, Regime-Aware Risk Aggregation (Q1):** Projecting risk drivers in invariant space while aggregating exposures in linear currency P&L (INR) via Meucci's conservation law of money resolves multi-frequency clock mismatches without relying on invalid square-root-of-time scaling. Pairing multi-timezone invariant alignment (`native_1d`, `utc_snap`, `2d_block_fhs`, `proxy_synced`), Schäfer–Guhr local normalization, causal EWMA volatility filtering (lambda 0.94 by default) with opt-in BNS Power/Bipower Variation jump detection and HAR-CJ-IV / VRP overlays, a 4-pillar global composite regime detector feeding Shannon-ESS-damped Entropy Pooling (ESS ratio at least 0.25), capped-and-gapped intraday stop-out path losses, deterministic contagion stress scenarios, and full Black–Scholes/Black–76 option revaluation captures non-normality, nonlinear convexity, and crisis correlation convergence without exposing daily risk forecasts to unstable high-dimensional copula or parametric tail-index noise.
2. **Estimation-Error-Resistant, Tail-Constrained Capital Allocation (Q2):** Reformulating capital allocation via convex Rockafellar–Uryasev CVaR/ES Sample-Average Approximation (`solve_convex_ru_cvar_saa`) with return shrinkage (omega 0.35, audited against the mandatory omega 0 `zero_alpha_saa` baseline), solvency-guarded concave downside log-growth, exact L1 turnover slacks, L2 concentration, and Minimum-Torsion `ENB_MT` crowding penalties protects the portfolio against Markowitz/Full-Kelly estimation-error maximization while honoring hard ES, stress, margin, leverage, and liquidation-horizon caps.
3. **Endogenous Market–Liquidity Coupling & Siloed Venue Funding (Q3):** Embedding regime-coupled spreads, exogenous plus endogenous liquidation (`psi_s`), mode-coupled cross-impact (`q_eff`), and super-diffusive multi-day exit drift (`Phi_exit`) directly inside the joint liquidity-adjusted scenario loss ensures liquidity frictions constrain capital ex-ante rather than appearing as post-hoc surprises. Enforcing siloed multi-venue collateral waterfalls with zero cross-venue netting, crisis margin hikes, collateral/FX haircuts, and 99th-percentile intraday variation-margin calls prevents funding squeezes from preceding price-risk breaches.
4. **Liquidity-Aware Dynamic Governance, Rigorous Validation & Modular Scalability (Q4–Q6):** Replacing unconstrained crisis re-optimization with a causal 4-state hysteresis governance machine (`Normal -> Caution -> Stress -> Recovery`) that trims top component-ES contributors first while moderating single-step haircuts under severe illiquidity curbs pro-cyclical fire-sale spirals. Grounding the entire pipeline in strict point-in-time causality (`timestamp <= as_of`), Kupiec/Christoffersen and regime-stratified VaR tests, McNeil–Frey bootstrap ES residuals (`K_hat`), Fissler–Ziegel joint scoring, 8-model competing tail benchmarks, guarded POT-GPD diagnostics (minimum threshold exceedances 10), Epps/refresh-time covariance audits, decoupled Tier 1/Tier 2 compute, and standardized strategy onboarding (`StrategyOnboardingSpec`) establishes a transparent, auditable foundation ready for phased institutional deployment.

`[Conservative policy assumption]` Equally important is **epistemic discipline**: the verified Python prototype (`tail_risk_alloc`) establishes mathematical coherence, causality, and architectural integration on controlled synthetic data (`seed = 42`), but live capital deployment at INR 800+ Crores remains strictly gated behind reconciled exchange feeds, arbitrage-free volatility surfaces, live Transaction Cost Analysis (TCA) impact calibration, conic solver migration, and 60-day shadow-mode independent Model Risk Management (MRM) sign-off.

---

## 7. Future Directions and Expansion Scope (Multi-Market, Multi-Frequency, Multi-Asset)

`[Proposed synthesis / innovation]` Because `tail_risk_alloc` isolates invariant alignment, pricing adapters, liquidity buckets, margin schedules, and convex optimization behind clean module boundaries, the framework can expand systematically across asset classes, execution frequencies, and global markets without rewriting its core mathematical engine.

### 7.1 Multi-Asset Expansion (Fixed Income, Rates, Credit, Commodities & Volatility Surfaces)

* **Arbitrage-Free Implied Volatility Surfaces & Exotic Pricers (Phase 2+):** Replace scalar scenario IV shifts in `pricing.py` with a parametric or spline-based arbitrage-free volatility surface `sigma(K, T)` capturing parallel level shifts, skew steepening, butterfly curvature, and term-structure inversion, reconciled daily to exchange settlement marks. Extend pluggable pricing adapters to American exercise, variance swaps, and barrier/exotic structures.
* **Fixed Income, Sovereign/Corporate Credit & Rates:** Introduce key-rate duration, yield-curve principal components (level, slope, curvature), and credit-spread invariants (e.g., CDX/iTraxx 5Y spreads and sovereign basis) into Tier 1 `scenarios.py`, paired with bond/CDS pricing adapters and separate OTC/RFQ liquidity buckets reflecting dealer-intermediated depth rather than central limit order books (CLOBs).
* **Characteristic-to-Covariance Stress Testing:** Extend deterministic stress scenarios by mapping observable asset and macro characteristics (e.g., news-flow intensity, geographic/commodity dependence, valuation dispersion) directly into implied stress covariance matrices, allowing Risk Ops to run interpretable "what-if" structural scenarios in characteristic space rather than applying opaque shocks directly to sample covariance matrices.

### 7.2 Multi-Frequency & Intraday Microstructure Expansion

* **Decoupled Real-Time Intraday Risk Ops Daemon & Sub-Minute Liquidity:** Pair the daily strategic allocator with a dedicated 1-to-5 minute production monitoring engine ingesting live order-book depth, crossed-quote alerts, feed-staleness throttles, and realized intraday variation-margin accruals—updating intraday kill-switch envelopes without introducing daily weight churn.
* **Multi-Period Optimal Execution & Limit-Order Intensity Models:** Bridge the boundary between Meucci's P8 (Optimization) and P9 (Execution) by linking strategic daily target weights `w_t*` to multi-period Almgren–Chriss / Gârleanu–Pedersen partial-adjustment trajectories and limit-order intensity models for large institutional unwinds across multi-day horizons (`T_eff > 1`).
* **High-Frequency Synchronized Realized Kernels:** Expand `compute_refresh_time_covariance` in `validate.py` with noise-robust multivariate realized kernels (Barndorff-Nielsen et al., 2011) to estimate intraday cross-asset covariance cleanly across ultra-high-frequency tick streams contaminated by bid–ask bounce.

### 7.3 Multi-Market & Global Institutional Scaling

* **Global Multi-Timezone & Multi-Currency Integration:** Scale `align_global_invariants` (`utc_snap`, `2d_block_fhs`, `proxy_synced`) across APAC, EMEA, and Americas venues, treating spot FX rates and cross-currency basis spreads as Tier 1 shared risk drivers (Eq. [(2.6.2)](#eq-2-6-2)) and enforcing automated Epps attenuation audits across every new regional pair.
* **Cross-Venue Collateral Optimization & Repo/Funding Stress:** Extend `compute_multi_venue_funding_waterfall` to model eligible non-cash collateral transformations (government bonds, T-bills, equity pledges), repo haircut spirals, and intraday liquidity transfer latencies between domestic CCPs (NSE Clearing) and international prime brokers.
* **Conic SOCP/MILP Solver Backend & Large-K Hierarchical Trees:** Migrate `solve_convex_ru_cvar_saa` to a dedicated conic solver (MOSEK / CLARABEL via CVXPY) supporting K >= 30 sleeves, S >= 2,000 scenarios, and exact mixed-integer lot constraints in sub-second wall-clock time, paired with hierarchical factor-tree crowding controls.
* **Phase-2 Deep / Neural Market Generators (Benchmarking Only):** Once multi-year tick and option-chain histories are onboarded, evaluate arbitrage-penalized implied-volatility surface generators (`VolGAN`), tail-elicitable scenario generators (`Tail-GAN`), correlation-matrix generators (`CorrGAN`), and signature-based two-sample discriminators (`Sig-MMD`) strictly as **Track A MRM challenger benchmarks** alongside the transparent FHS + Stress + Entropy Pooling champion engine—preserving full auditability and avoiding black-box training instability inside live capital allocation.

### 7.4 Arbitrage-Free Volatility Surfaces, Skew-Adjusted Greeks & Vola-P&L Attribution

`[Proposed synthesis / innovation]` In the baseline prototype, `nifty_opt_carry_1d` uses full Black–Scholes / Black–76 scenario revaluation driven by scalar ATM implied-volatility shifts (log implied-volatility changes), with analytical Greeks retained as diagnostics. For live institutional deployment, four targeted upgrades are proposed:

**1. Arbitrage-Free Surface Parameterization and Multi-Factor Shocks:** Parameterize total implied variance across log-moneyness `k = ln(K/F_t)` and maturity `tau` (for example, SSVI) while enforcing butterfly and calendar-arbitrage constraints (Gatheral, 2006; Gatheral & Jacquier, 2014). Tier 1 (`scenarios.py`) can then shock ATM level, downside skew, wing curvature, and term structure separately:

$$
\Delta \sigma_{i,s}^{\text{IV}}(k_i, \tau_i) = \Delta \sigma_s^{\text{ATM}} + \Delta b_s\mspace{3mu} k_i + \Delta c_s\mspace{3mu} k_i^2 + \Delta d_s\Bigl(\sqrt{\tau_i} - \sqrt{\tau_{\text{ref}}}\Bigr).
$$

**(7.4.1)**

**2. Skew-Adjusted Shadow Delta:** Spot exposure under a skew-aware surface differs from standard Black–Scholes delta when implied volatility varies with spot (Black, 1976; Cont, 2001):

$$
\Delta_{i,t}^{\text{shadow}} = \Delta_{i,t}^{\text{BS}} + \mathcal{V}_{i,t}^{\text{BS}} \cdot \frac{\partial \sigma_{\text{IV}}(K_i, \tau_i)}{\partial S_t}.
$$

**(7.4.2)**

**3. Granular Option P&L Explain:** Decompose total daily option P&L, including trades and execution, into carry, spot, surface/vega modes, cross-Greeks, and an unexplained residual (McNeil, Frey, & Embrechts, 2015):

$$
\begin{aligned}
\Delta V_{t+1}^{\text{opt,total}} ={}& \underbrace{\Theta_t\mspace{3mu}\Delta t}_{\text{Carry / Theta}} + \underbrace{\Delta_t\mspace{3mu}\Delta S_{t+1} + \tfrac{1}{2}\Gamma_t\mspace{3mu}(\Delta S_{t+1})^2}_{\text{Spot (Delta and Gamma)}} \\
&+ \underbrace{\mathcal{V}_t^{\text{lvl}}\Delta \sigma_{t+1}^{\text{lvl}} + \mathcal{V}_t^{\text{skew}}\Delta b_{t+1} + \mathcal{V}_t^{\text{wing}}\Delta c_{t+1}}_{\text{Surface / Vega Modes}} \\
&+ \underbrace{\text{Vanna}_t\mspace{3mu}\Delta S_{t+1}\Delta \sigma_{t+1} + \tfrac{1}{2}\text{Volga}_t\mspace{3mu}(\Delta \sigma_{t+1})^2}_{\text{Cross-Greeks (Vanna and Volga)}} + \underbrace{\text{P\char38L}_{t+1}^{\text{trade}}}_{\text{Trade / Fill}} + \underbrace{\varepsilon_{t+1}^{\text{unexplained}}}_{\text{Unexplained Residual}}.
\end{aligned}
$$

**(7.4.3)**

**4. Forward/Dividend Curves, Event Variance Clocks, and Expiry Dynamics:** Strip implied forwards and dividends from option chains, weight variance across scheduled event calendars alongside diffusive trading time, and model near-expiry gamma and pin risk as Phase 2 extensions.

* **Value Added:** Multi-factor surface shocks and skew-adjusted Greeks can capture asymmetric crash skew, wing convexity, and hedging sensitivity beyond scalar IV shifts. Granular Vola-P&L attribution and residual monitoring provide MRM and Risk Ops with daily diagnostics for surface miscalibration, feed errors, and execution slippage (Gatheral & Jacquier, 2014; McNeil, Frey, & Embrechts, 2015).

---

## 8. References

1. Acerbi, C., & Székely, B. (2014). *Backtesting Expected Shortfall.* MSCI Research Insight / *Risk*, December 2014.
2. Alfarano, S., Lux, T., & Wagner, F. (2008). Time-Variation of Higher Moments in a Financial Market with Heterogeneous Agents: An Analytical Approach. *Journal of Economic Dynamics and Control*, 32(1), 101–136.
3. Almgren, R., & Chriss, N. (2001). Optimal Execution of Portfolio Transactions. *Journal of Risk*, 3(2), 5–39.
4. Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007). Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility. *Review of Economics and Statistics*, 89(4), 701–720.
5. Artzner, P., Delbaen, F., Eber, J.-M., & Heath, D. (1999). Coherent Measures of Risk. *Mathematical Finance*, 9(3), 203–228.
6. Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2011). Multivariate Realised Kernels: Consistent Positive Semi-Definite Estimators of the Covariation of Equity Prices with Noise and Non-Synchronous Trading. *Journal of Econometrics*, 162(2), 149–169.
7. Barndorff-Nielsen, O. E., & Shephard, N. (2004). Power and Bipower Variation with Stochastic Volatility and Jumps. *Journal of Financial Econometrics*, 2(1), 1–37.
8. Barndorff-Nielsen, O. E., & Shephard, N. (2006). Econometrics of Testing for Jumps in Financial Economics Using Bipower Variation. *Journal of Financial Econometrics*, 4(1), 1–30.
9. Barone-Adesi, G., Giannopoulos, K., & Vosper, L. (1999). VaR without Correlations for Portfolios of Derivative Securities. *Journal of Futures Markets*, 19(5), 583–602.
10. Barone-Adesi, G., Giannopoulos, K., & Vosper, L. (2002). Backtesting Derivative Portfolios with Filtered Historical Simulation (FHS). *European Financial Management*, 8(1), 31–58.
11. Basel Committee on Banking Supervision (BCBS). (2019). *Minimum Capital Requirements for Market Risk (FRTB).* Bank for International Settlements.
12. Black, F. (1976). Studies of Stock Price Volatility Changes. *Proceedings of the 1976 Meetings of the American Statistical Association, Business and Economic Statistics Section*, 177–181.
13. Black, F., & Scholes, M. (1973). The Pricing of Options and Corporate Liabilities. *Journal of Political Economy*, 81(3), 637–654.
14. Bollerslev, T., Tauchen, G., & Zhou, H. (2009). Expected Stock Returns and Variance Risk Premia. *Review of Financial Studies*, 22(11), 4463–4492.
15. Bouamara, N., Boudt, K., & Vandenbroucke, J. (2019). *Predicting and Decomposing the Risk of Data-driven Portfolios.* SSRN Working Paper 3242137.
16. Bouchaud, J.-P., Bonart, J., Donier, J., & Gould, M. (2018). *Trades, Quotes and Prices: Financial Markets Under the Microscope.* Cambridge University Press.
17. Bouchaud, J.-P., & Potters, M. (2003). *Theory of Financial Risk and Derivative Pricing: From Statistical Physics to Risk Management* (2nd ed.). Cambridge University Press.
18. Bruder, B., Gaussel, N., Richard, J.-C., & Roncalli, T. (2013). *Regularization of Portfolio Allocation.* Lyxor Quantitative Research Working Paper.
19. Brunnermeier, M. K., & Pedersen, L. H. (2009). Market Liquidity and Funding Liquidity. *Review of Financial Studies*, 22(6), 2201–2238.
20. Busch, T., Christensen, B. J., & Nielsen, M. Ø. (2011). The Role of Implied Volatility in Forecasting Future Realized Volatility and Jumps in Foreign Exchange, Stock, and Bond Markets. *Journal of Econometrics*, 160(1), 48–57.
21. Cartea, Á., Jaimungal, S., & Penalva, J. (2015). *Algorithmic and High-Frequency Trading.* Cambridge University Press.
22. Cetingoz, A. R., & Lehalle, C.-A. (2026). Synthetic Data for Portfolios: A Throw of the Dice Will Never Abolish Chance. *Quantitative Finance*, 1–32.
23. Christoffersen, P. F. (2012). *Elements of Financial Risk Management* (2nd ed.). Academic Press.
24. Cont, R. (2001). Empirical Properties of Asset Returns: Stylized Facts and Statistical Issues. *Quantitative Finance*, 1(2), 223–236.
25. Cont, R., & Tankov, P. (2004). *Financial Modelling with Jump Processes.* Chapman & Hall/CRC.
26. Corsi, F. (2009). A Simple Approximate Long-Memory Model of Realized Volatility. *Journal of Financial Econometrics*, 7(2), 174–196.
27. Daníelsson, J. (2011). *Financial Risk Forecasting: The Theory and Practice of Forecasting Market Risk.* Wiley.
28. DeMiguel, V., Garlappi, L., & Uppal, R. (2009). Optimal Versus Naive Diversification: How Inefficient is the `1/N` Portfolio Strategy? *Review of Financial Studies*, 22(5), 1915–1953.
29. Epps, T. W. (1979). Comovements in Stock Prices in the Very Short Run. *Journal of the American Statistical Association*, 74(366), 291–298.
30. Fabozzi, F. J., Focardi, S. M., & Kolm, P. N. (2010). *Quantitative Equity Investing: Techniques and Strategies.* Wiley.
31. Fabozzi, F. J., Kolm, P. N., Pachamanova, D. A., & Focardi, S. M. (2007). *Robust Portfolio Optimization and Management.* Wiley.
32. Fissler, T., & Ziegel, J. F. (2016). Higher Order Elicitability and Osband's Principle. *Annals of Statistics*, 44(4), 1680–1707 (see also Fissler, Ziegel, & Gneiting, 2015, arXiv:1507.00244).
33. Fricke, D., & Lux, T. (2015). Core–Periphery Structure in the Overnight Money Market: Evidence from the e-MID Trading Platform. *Computational Economics*, 45(3), 359–395.
34. Gârleanu, N., & Pedersen, L. H. (2013). Dynamic Trading with Predictable Returns and Transaction Costs. *Journal of Finance*, 68(6), 2309–2340.
35. Gatheral, J. (2006). *The Volatility Surface: A Practitioner's Guide.* John Wiley & Sons.
36. Gatheral, J., & Jacquier, A. (2014). Arbitrage-free SVI volatility surfaces. *Quantitative Finance*, 14(1), 59–71.
37. Gneiting, T. (2011). Making and Evaluating Point Forecasts. *Journal of the American Statistical Association*, 106(494), 746–762.
38. Guhr, T., & Mühlbacher, A. (2015). *Extreme Portfolio Loss Correlations in Credit Risk.* Working Paper, University of Duisburg-Essen.
39. Hamilton, J. D. (1989). A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle. *Econometrica*, 57(2), 357–384.
40. Hayashi, T., & Yoshida, N. (2005). On Covariance Estimation of Non-Synchronously Observed Diffusion Processes. *Bernoulli*, 11(2), 359–379.
41. Huang, X., & Tauchen, G. (2005). The Relative Contribution of Jumps to Total Price Variance. *Journal of Financial Econometrics*, 3(4), 456–499.
42. Kolm, P. N., Tütüncü, R., & Fabozzi, F. J. (2014). 60 Years of Portfolio Optimization: Practical Challenges and Current Trends. *European Journal of Operational Research*, 234(2), 356–371.
43. Laloux, L., Cizeau, P., Bouchaud, J.-P., & Potters, M. (1999). Noise Dressing of Financial Correlation Matrices. *Physical Review Letters*, 83(7), 1467–1470.
44. Lamptey, W. W., Appiah, N., Shirvani, A., Ati-Tay, P., Rachev, S. T., & Fabozzi, F. J. (2026). Portfolio Optimization and Tail-Risk Analytics of Actively Managed ETFs. *Journal of Risk and Financial Management*, 19(9), 665.
45. Lehalle, C.-A., & Laruelle, S. (2018). *Market Microstructure in Practice* (2nd ed.). World Scientific.
46. Lezmi, E., Malongo, H., Roncalli, T., & Sobotka, R. (2019). *Portfolio Allocation with Skewness Risk: A Practical Guide.* Amundi Quantitative Research Working Paper.
47. Lezmi, E., Roncalli, T., & Xu, J. (2022). *Multi-Period Portfolio Optimization.* Amundi Quantitative Research Working Paper.
48. Longin, F. (Ed.). (2017). *Extreme Events in Finance: A Handbook of Extreme Value Theory and Its Applications.* Wiley.
49. López de Prado, M. (2018). *Advances in Financial Machine Learning.* Wiley.
50. Lux, T. (2008). The Markov-Switching Multifractal Model of Asset Returns: GMM Estimation and Linear Forecasting of Volatility. *Journal of Business & Economic Statistics*, 26(2), 194–210.
51. Lux, T., & Alfarano, S. (2016). Financial Power Laws: Empirical Evidence, Models, and Mechanisms. *Chaos, Solitons & Fractals*, 88, 3–18.
52. Lynch, D., Hasan, I., et al. (Eds.). (2019). *Validation of Risk Management Models for Financial Institutions: Theory and Practice.* Cambridge University Press.
53. Majumdar, S. N., Pal, A., & Schehr, G. (2020). Extreme Value Statistics of Correlated Random Variables: A Pedagogical Review. *Physics Reports*, 840, 1–32.
54. Mandelbrot, B. B., & Wallis, J. R. (1968). Noah, Joseph, and Operational Hydrology. *Water Resources Research*, 4(5), 909–918.
55. Mastromatteo, I., Benzaquen, M., Eisler, Z., & Bouchaud, J.-P. (2017). Trading Lightly: Cross-Impact and Optimal Portfolio Execution. *Risk*, July 2017.
56. McNeil, A. J., Frey, R., & Embrechts, P. (2015). *Quantitative Risk Management: Concepts, Techniques and Tools* (2nd ed., Rev. ed.). Princeton University Press.
57. Meerschaert, M. M., & Scheffler, H.-P. (2003). Portfolio Modeling with Heavy Tailed Random Vectors. In S. T. Rachev (Ed.), *Handbook of Heavy Tailed Distributions in Finance* (Ch. 15, pp. 595–640). Elsevier.
58. Meucci, A. (2005). *Risk and Asset Allocation.* Springer.
59. Meucci, A. (2008). Fully Flexible Views: Theory and Practice. *Risk*, 21(10), 97–102.
60. Meucci, A. (2011). The 'Prayer': Ten-Step Checklist for Advanced Risk and Portfolio Management. *GARP Risk Professional*, April 2011 (SSRN 1753788).
61. Meucci, A. (2012). *Fully Integrated Liquidity and Market Risk Model.* SSRN Working Paper 1838806.
62. Meucci, A., Santangelo, A., & Deguest, R. (2015). Risk Budgeting and Diversification Based on Optimized Uncorrelated Factors. *Risk*, 28(11), 70–75 (SSRN 2276632).
63. Meyer, C., & Quell, P. (2011). *Risk Model Validation: A Practical Guide to Addressing the Key Questions.* Risk Books.
64. Mittnik, S., & Paolella, M. S. (2003). Prediction of Financial Downside-Risk with Heavy-Tailed Conditional Distributions. In S. T. Rachev (Ed.), *Handbook of Heavy Tailed Distributions in Finance* (Ch. 9, pp. 385–404). Elsevier.
65. Morini, M. (2011). *Understanding and Managing Model Risk: A Practical Guide for Quants, Traders and Validators.* Wiley.
66. Münnix, M. C., Shimada, T., Schäfer, R., Leyvraz, F., Seligman, T. H., Guhr, T., & Stanley, H. E. (2012). Identifying States of a Financial Market. *Scientific Reports*, 2, 644.
67. National Stock Exchange of India (NSE). *Derivatives Market Contract Specifications & SPAN/Exposure Margin Reference* (`configs/nse_ops_2026_11_28.json`, retrieved `2026-11-28`).
68. Ortobelli, S., Huber, I., Rachev, S. T., & Schwartz, E. S. (2003). Portfolio Choice Theory with Non-Gaussian Distributed Returns. In S. T. Rachev (Ed.), *Handbook of Heavy Tailed Distributions in Finance* (Ch. 14, pp. 547–594). Elsevier.
69. Pachamanova, D. A., & Fabozzi, F. J. (2016). *Portfolio Construction and Analytics.* Wiley.
70. Palomar, D. P. (2025). *Portfolio Optimization: Theory and Application.* Cambridge University Press.
71. Ratliff-Crain, E., Van Oort, C. M., Bagrow, J., Koehler, M. T. K., & Tivnan, B. F. (2024). *Revisiting Cont's Stylized Facts for Modern Stock Markets.* Vermont Complex Systems Center / MITRE.
72. Rebonato, R. (2003). Theory and Practice of Model Risk Management. In *Modern Risk Management: A History*. Risk Books.
73. Rebonato, R. (2007). *Plight of the Fortune Tellers: Why We Need to Manage Financial Risk Differently.* Princeton University Press.
74. Rebonato, R. (2010). *Coherent Stress Testing: A Bayesian Approach to the Analysis of Financial Stress.* Wiley.
75. Rebonato, R. (2018). A Financially Justifiable and Practically Implementable Approach to Coherent Stress Testing. *Quantitative Finance*, 19(5), 727–742.
76. Rebonato, R., & Denev, A. (2014). *Portfolio Management Under Stress: A Bayesian-Net Approach to Coherent Asset Allocation.* Cambridge University Press.
77. Richard, J.-C., & Roncalli, T. (2019). *Constrained Risk Budgeting Portfolios: Theory, Algorithms, Applications & Puzzles.* arXiv:1902.05710.
78. Rockafellar, R. T., & Uryasev, S. (2000). Optimization of Conditional Value-at-Risk. *Journal of Risk*, 2(3), 21–41.
79. Roncalli, T. (2013). *Introduction to Risk Parity and Budgeting.* Chapman & Hall/CRC.
80. Roncalli, T., et al. (2021). *Liquidity Stress Testing in Asset Management (Comprehensive Report).* Amundi Quantitative Research.
81. Schäfer, R., & Guhr, T. (2010). Local Normalization: Uncovering Correlations in Non-Stationary Financial Time Series. *Physica A*, 389(18), 3856–3865.
82. Schmitt, T. A., Chetalova, D., Schäfer, R., & Guhr, T. (2013). Non-Stationarity in Financial Time Series: Generic Features and Tail Behavior. *EPL (Europhysics Letters)*, 103(5), 58003.
83. Tasche, D. (2008). Capital Allocation to Business Units and Sub-Portfolios: The Euler Principle. In *Pillar II in the New Basel Accord: The Challenge of Economic Capital* (pp. 423–453). Risk Books.
84. Vuletić, M., Prenzel, F., & Cucuringu, M. (2024). Fin-GAN: Forecasting and Classifying Financial Time Series via Generative Adversarial Networks (see also Cont, Cucuringu, & Zhang, *Tail-GAN*; Vuletić & Cont, *VolGAN*).
85. Zumbach, G. (2009). Time Reversal Invariance in Finance. *Quantitative Finance*, 9(5), 505–515.
86. Board of Governors of the Federal Reserve System. (2011). *Supervisory Guidance on Model Risk Management*, SR 11-7, April 4, 2011.
87. Office of the Comptroller of the Currency. (2011). *Supervisory Guidance on Model Risk Management*, OCC Bulletin 2011-12, April 4, 2011.
