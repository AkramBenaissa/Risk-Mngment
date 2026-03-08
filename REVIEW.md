# Assignment Compliance Review (NVDA notebook draft)

## Overall verdict
Your draft is **strong and close to complete**, but it does **not yet fully satisfy the assignment “perfectly”**. The core quantitative sections are present, but a few mandatory details and methodological clarifications should be fixed before submission.

## Requirement-by-requirement check

1. **Select stock + download daily data (adjusted close)**  
   **Status: Partially compliant**. You selected NVDA and used daily series, but your text/code labels the series as `Price` from Bloomberg fields and does not explicitly prove this is **adjusted close** (assignment explicitly requests adjusted close).

2. **Estimate parameters (r, T, annualized volatility) + source**  
   **Status: Mostly compliant**. You set 3M maturity, 3M T-bill as risk-free, and annualized volatility from recent log-returns. Source is cited as Bloomberg. Good.

3. **Black-Scholes + assumptions + call at strike K=mean(mu) + put via parity + put payoff/PnL**  
   **Status: Compliant**. Definitions, assumptions, formulas, call, put by parity, payoff and PnL are included.

4. **Greeks definitions + calculations for call (Delta, Gamma, Theta daily, Vega for +2.5% vol, Rho for +1.4% rate) + interpretation**  
   **Status: Compliant**. You compute all requested Greeks and interpret them.

5. **Implied volatility definition + characteristics + compute IV for call and put; market price from chain or ±25% assumption**  
   **Status: Compliant**. You define IV and use Newton-Raphson with a +25% market-price assumption.

6. **Stochastic processes + GBM definition + MC call pricing (20,000 sims), local vol optional**  
   **Status: Compliant (and beyond)**. GBM and MC are implemented with 20,000 simulations. Local vol section included.

7. **Define hedging: what, why, who, approaches**  
   **Status: Compliant**.

8. **Delta hedging (optional)**  
   **Status: Done (optional)**. You provide covered-call/protective-put logic, rebalancing after +$1.5 move, and interpretation.

9. **Gamma hedging (optional)**  
   **Status: Done (optional)**.

10. **Vega hedging (optional)**  
    **Status: Done (optional)**.

11. **Theta hedging (optional)**  
    **Status: Done (optional)**.

12. **American call with Binomial model (NEW, mandatory)**  
    **Status: Compliant**. You implement CRR binomial pricing for an American call and compare against BSM.

## Critical issues to fix before submission

1. **Adjusted close requirement is not explicitly locked down**  
   Add a clear statement + code proof that the imported NVDA price field is adjusted close (or equivalent total-return-adjusted series from Bloomberg).

2. **Potential mismatch between assignment wording and your normal CDF implementation note**  
   You say “do not use Python library for Black-Scholes, implied vol, GBM, local vol equations.” You coded formulas yourself, which is good, but still call `scipy.stats.norm.cdf` for CDF. This is often accepted, but some graders may interpret the instruction strictly. Safer: implement CDF directly (e.g., via `math.erf`) and remove SciPy dependency for pricing blocks.

3. **Put payoff/PnL narrative uses current spot as if expiry**  
   You compute payoff at current spot (“as if expires today”). This is mathematically fine as an illustration, but should be clearly labeled as a scenario, not actual expiration payoff unless you define `S_T = S_current` scenario.

4. **Binomial model uses only 3 steps**  
   A 3-step tree is pedagogical but too coarse. Add convergence check (`n=50,100,200`) and report stable American call value.

5. **Reproducibility / deliverable packaging**  
   Assignment asks for dataset + Python script. Your output is notebook-derived text. Provide:
   - a clean `.py` script,
   - explicit dataset files (or script to download data),
   - fixed random seed and “how to run” instructions.

## Nice-to-have improvements

- Add a concise “inputs table” and a final “results table” (BSM call/put, IVs, MC prices, Greeks).
- Clarify units consistently (per option, per contract, per 1% vol/rate).
- Explicitly state whether NVDA dividend yield is set to zero and why.

## Final assessment
If submitted as-is, this is likely a **good-to-very-good** report, but **not perfect** against strict grading rubrics due mainly to:
- adjusted close evidence,
- strict no-library interpretation for normal CDF,
- coarse binomial discretization,
- packaging as required dataset + script deliverable.
