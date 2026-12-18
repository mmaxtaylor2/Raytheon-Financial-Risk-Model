# Raytheon Financial Risk & Resilience Analysis

Tests how much rate and cost pressure RTX's valuation can absorb, using a DCF with WACC and margin stress tests plus a Python peer benchmark.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1xDqe5Ms85I5aapY7dcH9hZSisjrabVbkXWgWOXCfNg4/edit?usp=sharing)

![RTX vs. defense peers](charts/rtx_vs_peers.png)

## Results

- **RTX roughly tripled** from 2021 to late 2025, ahead of Lockheed, Northrop and General Dynamics
- It trades at the **richest multiple in the peer set** (19.6x EV/EBITDA vs. 14.8–18.1x)
- **Base case:** fair value is close to the current price. Upside needs margin expansion or a lower discount rate
- **Downside:** shows up when cost pressure and high rates persist together
- **Bottom line:** valuation is more sensitive to rates and cost structure than to revenue growth

## How It Works

- **Google Sheets:** DCF with WACC sensitivity, cost-escalation stress tests, base/upside/downside scenarios
- **Python:** pulls price and peer data (RTX, LMT, GD, NOC, ITA), normalizes multiples, and builds the benchmark charts

## Files

```
memo/        executive summary
scripts/     market data pulls and peer benchmarking
charts/      generated peer charts
models/      valuation logic
assets/      model screenshots
```

Full framework, assumptions and screenshots: [METHODOLOGY.md](METHODOLOGY.md)
