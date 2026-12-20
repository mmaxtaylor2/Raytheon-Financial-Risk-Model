# Raytheon Financial Risk & Resilience Analysis: Methodology

The full write-up behind the [README](README.md): framework, assumptions, outputs and screenshots.

## Business Question
How resilient is RTX’s valuation and financial profile if interest rates remain elevated and defense-sector cost pressures persist?

This project evaluates whether RTX’s current market pricing is supported by realistic assumptions around discount rates, margin durability, and operating risk — or whether downside risk emerges under a higher-for-longer rate environment.

---

## Why This Matters
In long-cycle, capital-intensive industries such as defense, valuation risk is often driven less by revenue growth and more by **discount rates, cost escalation, and cash-flow durability**.

As interest rates rise and input costs remain volatile, FP&A, treasury, and strategy teams must understand:
- How sensitive enterprise value is to changes in WACC  
- Whether margins can absorb cost pressure without eroding returns  
- How valuation confidence changes under downside macro scenarios  

This analysis mirrors the type of stress testing used in:
- Corporate FP&A and long-range planning  
- Treasury and capital allocation decisions  
- Defense program finance and contract evaluation  

---

## Analytical Framework
The model is structured as a **financial risk and valuation-stability assessment**, rather than a pure equity-selection exercise:

- Discounted cash flow framework with explicit WACC sensitivity  
- Margin and cost-escalation stress testing  
- Scenario analysis across base, upside, and downside cases  
- Peer benchmarking to contextualize valuation outcomes  
- Decision thresholds based on NPV and IRR relative to WACC  

All outputs are directly linked to rate, cost, and operating assumptions to ensure traceability and transparency.

---

## Analytical Tooling & Validation
The analysis combines spreadsheet-based financial modeling with Python-based market validation to ensure conclusions are both internally consistent and externally grounded.

Google Sheets was used as the primary modeling environment for:
- Discounted cash flow construction
- Rate and cost sensitivity analysis
- Scenario modeling and valuation interpretation

Python was used to support and validate the analysis by:
- Pulling historical price and peer data (RTX, LMT, GD, NOC, ITA)
- Normalizing valuation multiples for cross-company comparison
- Generating benchmark and sensitivity visuals
- Cross-checking model conclusions against observed market pricing

This hybrid workflow mirrors how finance teams use programmatic tools to validate spreadsheet-driven conclusions rather than replacing judgment with automation.

---

## Key Assumptions
- Interest rates remain structurally higher relative to the prior decade  
- Cost escalation pressure persists across labor and materials  
- Defense demand remains stable, but margin expansion is constrained  
- Valuation decisions must clear both IRR hurdles and WACC-based thresholds  

Assumptions are intentionally conservative to test **valuation durability**, not to optimize upside scenarios.

---

## Key Findings
- My base-case DCF (6.83% WACC, 1.5% terminal growth) gives about $84 a share against a $184 price
- Even the most generous cell in the sensitivity table (5.8% WACC, 3% terminal growth) reaches only about $173, so the market price assumes more growth, wider margins or a lower discount rate than any case I modeled
- RTX trades at the richest EV/EBITDA multiple in the peer group (19.6x vs. 14.8–18.1x) after nearly tripling since the end of 2020
- Downside risk grows if cost pressure and high rates persist together

Valuation outcomes are more sensitive to **the discount rate and terminal assumptions** than to near-term revenue growth.

---

## Decision Implications
- Capital allocation decisions should prioritize margin resilience over growth optimism  
- Valuation confidence depends heavily on discount-rate assumptions in a higher-rate regime  
- Management guidance should be evaluated through a rate- and cost-adjusted lens  
- RTX appears better suited for stability-oriented portfolios than for aggressive re-rating strategies  

This project demonstrates how finance teams translate macro conditions into **risk-aware valuation judgment**, not just point estimates.

---

## Supporting Context
*A short executive memo summarizing the program-finance logic and valuation conclusions is included in the repository for additional context.*

---

## Appendix: Model Screenshots (Executive Review Views)

*Screenshots reflect executive-level outputs and decision-support views.  
The full underlying model is maintained in Google Sheets.*

### RTX Public Data & Baseline Inputs
![Overview](assets/1.png)

### Valuation Sensitivity (Rates & Cost Pressure)
![DCF bridge](assets/rtx_dcf_bridge.png)

![Sensitivity](assets/rtx_sensitivity.png)

### Scenario Outcomes (Base / Upside / Downside)

