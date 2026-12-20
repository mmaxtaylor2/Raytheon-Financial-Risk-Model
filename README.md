# Raytheon (RTX) Valuation and Rate Risk

**Skills:** Google Sheets · DCF valuation · WACC · sensitivity tables · Python (pandas, yfinance, matplotlib) · peer benchmarking

**Keywords:** DCF valuation · Financial modeling · Sensitivity analysis · Comparable company analysis · WACC

I wanted to see what you have to believe to justify RTX's share price after its big run. I built a 5-year DCF with WACC and terminal growth sensitivities in Google Sheets, and used Python to benchmark RTX against Lockheed, Northrop, General Dynamics and the ITA defense ETF.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1xDqe5Ms85I5aapY7dcH9hZSisjrabVbkXWgWOXCfNg4/edit?usp=sharing)

![RTX vs. defense peers](charts/rtx_vs_peers.png)

**What I found**
- **RTX nearly tripled (2.9x) from the end of 2020 to the end of 2025,** ahead of General Dynamics (2.6x), Northrop (2.0x) and Lockheed (1.6x)
- **It trades at the richest multiple in the group:** 19.6x EV/EBITDA vs. 14.8–18.1x for the peers
- **My base-case DCF gives about $84 a share against a $184 price.** Even the most generous cell in the sensitivity table (5.8% WACC, 3% terminal growth) only reaches about $173
- So the price assumes faster growth, wider margins or a lower discount rate than my base case. Valuation moves far more with WACC and terminal growth than with revenue growth

![DCF bridge](assets/rtx_dcf_bridge.png)

![Sensitivity](assets/rtx_sensitivity.png)

**Run it:**
```bash
pip install -r requirements.txt
python scripts/rtx_data_pull.py     # prices and peer data
python scripts/rtx_comps_table.py   # peer multiples
python scripts/rtx_charts.py        # charts
```

**Notes:** the valuation date is December 30, 2025, using trailing-twelve-month inputs through Q3 2025. Year 1 free cash flow ($6.5B) sits below the $7.9B RTX later reported for 2025 and its 2026 guidance of $8.25–8.75B, so the forecast leans conservative. The DCF itself lives in the Google Sheet. `models/` holds a separate Python program-finance example (NPV/IRR against a hurdle rate). Full framework and screenshots: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Yahoo Finance + 10-K<br/>price, debt, margins"]
    S1["WACC<br/>CAPM + cost of debt"]
    S2["5-year DCF<br/>FCFF + terminal value"]
    S3["Sensitivity grid<br/>WACC × growth"]
    S4["Peer comps<br/>EV/EBITDA, price index"]
    S0 --> S1 --> S2 --> S3 --> S4
```
