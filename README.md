# Global Multi-Asset Factor Strategy
## Factor Investing with FX Hedging & ESG Overlay

A comprehensive systematic investment framework applied to a 
24-stock universe spanning US, European, and Japanese equities,
comparing four portfolio variants across factor selection,
ESG screening, and currency hedging decisions.

## Framework Overview

### Layer 1 — Multi-Factor Stock Selection
Three-factor scoring model with sector neutralisation:
- **Quality:** ROE and debt-to-equity (sector-neutralised z-scores)
- **Value:** P/E and P/B ratios (inverse scored)
- **Momentum:** 12-1 month cross-sectional momentum

### Layer 2 — ESG Overlay
Exclusion of fossil fuel producers (XOM, SHEL, TTE) based on
GICS sector classification. ESG-screened portfolio replaces
excluded names with next-highest factor-scored eligible stocks.

### Layer 3 — FX Risk Management
International equity exposure introduces currency risk:
- EUR/USD for European holdings
- JPY/USD for Japanese holdings
- Unhedged: local return + FX return
- Hedged: local return only (FX exposure eliminated)

## Four Portfolio Variants

| Portfolio | Factor | ESG | FX |
|-----------|--------|-----|----|
| All-Factor Unhedged | ✓ | ✗ | Unhedged |
| All-Factor Hedged | ✓ | ✗ | Hedged |
| ESG-Factor Unhedged | ✓ | ✓ | Unhedged |
| ESG-Factor Hedged | ✓ | ✓ | Hedged |

## Results (Jan 2020 – Dec 2024)

| Metric | All Unhedged | All Hedged | ESG Unhedged | ESG Hedged | S&P 500 |
|--------|-------------|------------|--------------|------------|---------|
| Ann. Return | 15.34% | 16.97% | 15.66% | 17.31% | 14.37% |
| Volatility | 19.67% | 19.47% | 19.01% | 18.78% | 21.00% |
| Sharpe | 0.53 | 0.61 | 0.56 | 0.66 | 0.45 |
| Max Drawdown | -33.29% | -32.96% | -30.50% | -29.17% | -33.72% |
| Track. Error | 7.69% | 7.34% | 7.82% | 7.43% | — |

## Key Findings

**FX hedging added 163bps annually.** EUR and JPY weakened 
against USD over 2020-2024 due to divergent monetary policy 
(Fed tightening vs ECB/BoJ dovishness). Hedging eliminated 
this drag — hedged portfolios outperformed unhedged equivalents 
by 163bps with marginally lower volatility.

**ESG screening improved risk-adjusted returns.** Excluding 
fossil fuel producers reduced max drawdown by 379bps (unhedged) 
and 379bps (hedged) while improving Sharpe ratio — consistent 
with energy sector underperformance during the clean energy 
transition period.

**Best portfolio: ESG-Factor Hedged.** Combining both overlays 
delivered 17.31% annualised return with 0.66 Sharpe and 
-29.17% max drawdown — outperforming the S&P 500 on every 
risk-adjusted metric while maintaining lower volatility 
(18.78% vs 21.00%).

**Sector neutralisation prevented factor concentration.** 
Raw factor scores concentrated 44% in Financials. 
Sector-neutralised scores distributed exposure across all 
sectors, isolating stock-specific alpha from sector bets.

## Files
- `global_factor_strategy.ipynb` — full analysis notebook
- `global_factor_fx_esg.png` — six-panel research dashboard

## Tech Stack
Python, Pandas, NumPy, yfinance, Matplotlib, Seaborn
