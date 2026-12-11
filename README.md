# Brent Crude Price Tracker

A Python project analysing monthly Brent crude oil prices from January 2016 to November 2026, built around a reusable `Commodity` class.

## What it does
- Loads 131 months of Brent prices with pandas and plots them
- Calculates monthly returns, a 12-month moving average and maximum drawdown
- Finds the biggest monthly rises and falls
- Wraps the analysis in a `Commodity` class, so the same code works for any commodity
- Extends it with a `CommodityPlus` subclass that adds volatility and yearly returns
- Charts major market events: the 2020 Covid demand collapse, Russia's invasion of Ukraine and the 2026 Strait of Hormuz disruption

## Results
| Measure | Value |
|---|---|
| Lowest price | $18.38 (Apr 2020) |
| Highest price | $123.93 (Oct 2026) |
| Biggest monthly rise | +59.8% (May 2020) |
| Biggest monthly fall | −42.6% (Apr 2020) |
| Maximum drawdown | −77.3% (Oct 2018 peak to Apr 2020) |
| Monthly volatility | 12.2% |

## How to run
Open the notebook in Google Colab (File → Upload notebook) and run each cell from top to bottom. The data is built into the notebook, so nothing else is needed.

## What I learned
I expected Brent's biggest risk to come from wars and supply disruption, but the largest fall in the data was the 2020 Covid demand collapse, a 77% drawdown from the 2018 peak. Building this project also taught me why programmers use classes: once the analysis lived inside a `Commodity` class, I could extend it with a subclass for volatility without touching the original code.

## Data source
U.S. Energy Information Administration, Crude Oil Prices: Brent - Europe [MCOILBRENTEU], retrieved from FRED, Federal Reserve Bank of St. Louis: https://fred.stlouisfed.org/series/MCOILBRENTEU
