# Spain Daily Peak Price Risk Report

_Observed OMIE prices plus an illustrative paper position._

## Market data and assumptions

| Item | Value | Type |
|---|---:|---|
| Latest observed daily peak | €232.26/MWh | market data |
| 30-day volatility of daily changes | €46.58/MWh | calculated |
| Paper position | long 100 MWh | assumption |
| Paper capital | €500,000 | assumption |
| 95% VaR appetite | €10,000 | assumption |

## Parametric one-day VaR

| Position | VaR 95% | VaR 99% |
|---|---:|---:|
| Long 100 MWh | €7,661 | €10,835 |

VaR is not a maximum possible loss.

## Volatility regime

- 30-day volatility: **€46.58/MWh**
- 90-day volatility: **€47.57/MWh**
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

- VaR-derived maximum: **131 MWh**
- Separate volume maximum: **2,000 MWh**
- Binding maximum: **131 MWh**

## Latest model forecast

- Target date: **2026-12-18**
- Forecast daily peak: **€116.30/MWh**
- Forecast firm residual demand: **210,969 MWh**

## Limitations

Educational only. Excludes transaction costs, liquidity, basis, shape, collateral,
credit, imbalance and operational constraints.
