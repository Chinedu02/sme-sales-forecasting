# Daily Sales Forecasting: SARIMA vs Prophet vs XGBoost

> **These results use simulated data.** No real business or real Paystack transactions were analysed. The project demonstrates a forecasting pipeline designed to accept a Nigerian SME's Paystack API data.

## Summary
- The model chosen on validation, **SARIMA with calendar flags**, had a test MASE **39.3% lower** than the seasonal naive baseline at 7 days and **50.6% lower** at 30 days.
- Payday and public holiday flags reduced MASE for all three models, by **12.8% to 23.8%** across both horizons and both evaluation periods.
- On the 7-day test, Prophet with calendar flags (0.661) did better than the chosen SARIMA model (0.720).

## Questions
1. Which model best forecasts daily sales 7 and 30 days ahead?
2. Do payday and public holiday indicators improve accuracy?

## Data
| Item | Value |
|---|---|
| Source | Simulator shaped like Paystack `GET /transaction` output |
| Transactions | 88,620 |
| Period | 2 January 2023 to 2 December 2026 (1,431 days) |
| Zero-sales days | 0 |
| Unit | Sales index (average day = 100) |

The simulator **deliberately includes** an upward trend, a weekly pattern, a payday uplift, a holiday drop and random variation. Finding these effects shows that the pipeline can detect known patterns. It is not evidence about how Nigerian customers behave.

## Method
- **Models:** seasonal naive (baseline), SARIMA (2,0,2)x(0,1,1,7), Prophet, XGBoost.
- **Calendar flags:** payday (25th to 3rd of the month) and Nigerian public holidays. Each non-baseline model was run with and without them.
- **Validation:** rolling origin over 120 days (7 origins), used to choose the model.
- **Test:** a later 90 days (5 origins), not used to choose it.
- **Metrics:** MAE, RMSE (index points) and MASE (lower is better). The 7-day and 30-day scores average errors over all days in the horizon.

## Exploring the data
![Daily sales](01_sales.png)

Sales trend upward over the period, with large day-to-day swings.

![Calendar effects](02_calendar.png)

Saturday is the strongest day and Sunday the weakest. Average sales are higher in the payday window and lower on public holidays.

## Validation results
| Model | 7d MAE | 7d RMSE | 7d MASE | 30d MAE | 30d RMSE | 30d MASE |
|---|---|---|---|---|---|---|
| SARIMA + calendar | 13.127 | 15.865 | **0.623** | 13.273 | 16.758 | **0.630** |
| Prophet + calendar | 14.496 | 17.402 | 0.688 | 14.051 | 17.629 | 0.667 |
| XGBoost + calendar | 15.071 | 18.647 | 0.715 | 14.509 | 18.686 | 0.689 |
| SARIMA | 16.067 | 18.585 | 0.763 | 17.280 | 21.529 | 0.821 |
| Prophet | 17.587 | 20.425 | 0.835 | 17.761 | 22.378 | 0.844 |
| XGBoost | 17.701 | 21.420 | 0.841 | 17.971 | 22.765 | 0.854 |
| Seasonal naive | 28.079 | 32.373 | 1.333 | 26.093 | 32.765 | 1.239 |

## Test results
| Model | 7d MAE | 7d RMSE | 7d MASE | 30d MAE | 30d RMSE | 30d MASE |
|---|---|---|---|---|---|---|
| SARIMA + calendar | 15.355 | 18.966 | 0.720 | 13.954 | 17.727 | **0.655** |
| Prophet + calendar | 14.090 | 17.283 | **0.661** | 14.226 | 17.696 | 0.667 |
| XGBoost + calendar | 16.775 | 21.672 | 0.787 | 15.883 | 20.450 | 0.745 |
| SARIMA | 17.717 | 21.167 | 0.831 | 17.713 | 22.058 | 0.831 |
| Prophet | 17.131 | 20.246 | 0.804 | 18.657 | 23.141 | 0.875 |
| XGBoost | 19.253 | 23.204 | 0.903 | 19.704 | 24.431 | 0.925 |
| Seasonal naive | 25.280 | 31.040 | 1.186 | 28.245 | 35.136 | 1.325 |

## Effect of calendar flags
Change in MASE after adding the flags (negative = less error).

| Horizon | Model | Validation | Test |
|---|---|---|---|
| 7 days | SARIMA | -18.3% | -13.4% |
| 7 days | Prophet | -17.6% | -17.8% |
| 7 days | XGBoost | -15.0% | -12.8% |
| 30 days | SARIMA | -23.3% | -21.2% |
| 30 days | Prophet | -21.0% | -23.8% |
| 30 days | XGBoost | -19.3% | -19.5% |

## 30-day forecast
![Forecast](03_forecast.png)

SARIMA with calendar flags, forecasting from 3 December 2026. The actual values shown are simulated.

## Conclusion
On this simulated series, calendar information improved every model, and SARIMA with calendar flags was a strong choice. Its lead over Prophet was small at 30 days and reversed on the 7-day test, so no model is clearly best.

## Limitations
- Simulated data is cleaner than real sales: no outages, promotions, stock-outs or price changes.
- The payday and holiday effects were built into the data using the same definitions the models received.
- Only 7 validation and 5 test origins, with overlapping 30-day windows; no significance test was run.
- Weekend effects were not tested separately.

## Next step
Run the pipeline on a consenting business's Paystack data. That would also miss cash and other off-platform sales.

## How to run
Open `sales_forecasting_paystack.ipynb` in Google Colab and run all cells. Demo mode is the default. For real data, obtain written consent (`consent_letter.md`), add a Colab Secret `PAYSTACK_KEY` and set `USE_DEMO = False`. The demo end date is fixed at 2 December 2026. Results may still differ slightly across library versions.

## Repository contents
| File | Purpose |
|---|---|
| `sales_forecasting_paystack.ipynb` | Full analysis |
| `01_sales.png`, `02_calendar.png`, `03_forecast.png` | Charts |
| `requirements.txt` | Python libraries used |
| `consent_letter.md` | Consent template for real data |

## Software versions
Python 3.13.18 (Google Colab). Library versions are listed in `requirements.txt`.

## Author
Okeibunor Marvellous Chinedu  
GitHub: [@Chinedu02](https://github.com/Chinedu02)
