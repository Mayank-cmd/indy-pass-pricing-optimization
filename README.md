# Indy Pass Ski Pass Pricing Optimization

**MISM 6206 — Modeling for Business | Spring 2026**  
**Northeastern University — D'Amore-McKim School of Business**

## Overview

A pricing optimization model for the Indy Pass multi-resort ski pass, analyzing whether Indy should raise prices given evidence of significant excess demand (37-minute sellout, April 2026).

## Key Finding

The revenue-maximizing price increase sits between **+$20 and +$42** depending on retention assumptions. We recommend **+$30** as a first move ($399 Base / $449 Indy+), with a Year-2 checkpoint to refine based on observed renewal data.

## Model Features

- Exponential demand model with cross-price substitution effects
- Competitor-anchored demand dampener (logistic ceiling at ~55% of Ikon Base)
- Capacity-constrained pricing analysis motivated by 37-minute sellout
- Logistic retention decay model anchored to verified 71% auto-renewal rate
- 10,000-trial Monte Carlo simulation with sensitivity analysis
- Multi-year (5-year) revenue optimization with waitlist dynamics

## Repository Structure

```
notebooks/       Jupyter notebooks with full analysis (v7 + rebuilt versions)
report/          Team report and technical appendices (PDF)
presentation/    Final slide deck (PDF)
```

## Data Sources

| Data Point | Value | Source | Status |
|---|---|---|---|
| Indy Base price | $369 | indyskipass.com | Verified |
| Indy+ price | $419 | indyskipass.com | Verified |
| Epic Pass | $1,089 | epicpass.com | Verified |
| Ikon Base | $949 | ikonpass.com | Verified |
| Auto-renewal rate | 71% | Mogensen letter, Feb 2026 | Verified |
| 37-min sellout | Apr 3, 2026 | Indy Pass press release | Verified |
| Baseline sales | 75K + 25K | Industry estimate | Assumed |
| Capacity cap | 120,000 | Sellout behavior | Assumed |

## Tools

- Python: `scipy.optimize` (SLSQP), `numpy`, `matplotlib`, `pandas`
- Jupyter Notebook / Google Colab

## References

- Malasevska & Haugom (2018) — Ski pass pricing, elasticity estimates
- Holmgren & McCracken (2014) — Cross-price elasticity between pass tiers
- Mydland, Haugom & Malasevska (2020) — Logit price-response form
- Phillips (2005) — Exponential demand form for pricing optimization
- Lai (2019) — Epic/Ikon market effects on independent resorts

## AI Disclosure

This project used Claude (Anthropic) to assist with mathematical formulation, Python code development, model debugging, literature search, and document formatting. All modeling decisions, parameter assumptions, result interpretation, and business recommendations were made by the team.
