# Spain Daily Peak Price Risk Report

_Observed OMIE prices plus an illustrative paper position._

## Market data and assumptions

| Item | Value | Type |
|---|---:|---|
| Latest observed daily peak | €300.00/MWh | market data |
| 30-day volatility of daily changes | €59.58/MWh | calculated |
| Paper position | long 100 MWh | assumption |
| Paper capital | €500,000 | assumption |
| 95% VaR appetite | €10,000 | assumption |

## Parametric one-day VaR

| Position | VaR 95% | VaR 99% |
|---|---:|---:|
| Long 100 MWh | €9,801 | €13,861 |

VaR is not a maximum possible loss.

## Volatility regime

- 30-day volatility: **€59.58/MWh**
- 90-day volatility: **€48.61/MWh**
- Regime: **NORMAL**

## Absolute price-shock stresses

| Price shock | Paper P&L |
|---:|---:|
| -100 €/MWh | -10,000 € |
| -50 €/MWh | -5,000 € |
| +50 €/MWh | +5,000 € |
| +100 €/MWh | +10,000 € |
| +200 €/MWh | +20,000 € |

## Position sizing

- VaR-derived maximum: **102 MWh**
- Separate volume maximum: **2,000 MWh**
- Binding maximum: **102 MWh**

## Latest model forecast

- Target date: **2026-12-05**
- Forecast daily peak: **€178.47/MWh**
- Forecast firm residual demand: **365,664 MWh**

## Limitations

Educational only. Excludes transaction costs, liquidity, basis, shape, collateral,
credit, imbalance and operational constraints.
