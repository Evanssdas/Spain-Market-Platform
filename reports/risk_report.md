# Spain Daily Peak Price Risk Report

_Observed OMIE prices plus an illustrative paper position._

## Market data and assumptions

| Item | Value | Type |
|---|---:|---|
| Latest observed daily peak | €239.05/MWh | market data |
| 30-day volatility of daily changes | €55.42/MWh | calculated |
| Paper position | long 100 MWh | assumption |
| Paper capital | €500,000 | assumption |
| 95% VaR appetite | €10,000 | assumption |

## Parametric one-day VaR

| Position | VaR 95% | VaR 99% |
|---|---:|---:|
| Long 100 MWh | €9,115 | €12,892 |

VaR is not a maximum possible loss.

## Volatility regime

- 30-day volatility: **€55.42/MWh**
- 90-day volatility: **€48.46/MWh**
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

- VaR-derived maximum: **110 MWh**
- Separate volume maximum: **2,000 MWh**
- Binding maximum: **110 MWh**

## Latest model forecast

- Target date: **2026-12-13**
- Forecast daily peak: **€170.49/MWh**
- Forecast firm residual demand: **287,975 MWh**

## Limitations

Educational only. Excludes transaction costs, liquidity, basis, shape, collateral,
credit, imbalance and operational constraints.
