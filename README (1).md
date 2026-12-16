# Egyptian pound crash risk and Brent oil: does an oil call spread hedge a long-EGP trade?

This model was built for a UCL Hedge Fund Society macro pitch: **long the Egyptian pound (short USD/EGP) through 3-month Egyptian T-bills, hedged with a Brent call spread** (options on BNO, the Brent oil ETF).

The hedge only makes sense if sharp oil rises are a main cause of pound crashes. The model asks two questions:

1. **How likely is a pound crash when Brent has risen?** P(crash | Brent up x% over 3 months)
2. **What share of crash risk comes from oil?** P(oil | crash)

A *crash* is a month in which the official USD/EGP rate (CBE mid rate, month end) rises by 5% or more.

## Method

- **Raw evidence:** crash rate in oil-spike months (Brent up 20%+ over 3 months) against other months, before and after 2022, with a one-sided Fisher exact test.
- **Firth (penalised) logit:** crash ~ Brent 3-month change + VIX + US 2-year yield 3-month change. Firth (1993) corrects the small-sample bias of logits with rare events (10 crashes in 142 months).
- **Random forest:** 500 trees, max depth 3, at least 5 months per leaf. It also uses Brent's 1-month change, Brent against its 12-month average, last month's USD/EGP move and the CBE overnight rate.
- **Two weightings:** every month equal ("full"), and "recent", where weights halve every 36 months back from Oct 2026. The recent weighting reflects today's Egypt: an energy importer since 2022, with large foreign T-bill holdings and a floating pound since March 2024.
- **Oil share of crash risk:** crash months are re-predicted with every oil rise removed (oil inputs capped at zero). The share of predicted risk that disappears is the oil share.
- **Danger threshold:** the Brent 3-month rise at which crash probability reaches twice the average-month rate.
- **Uncertainty:** 90% intervals from a 12-month circular block bootstrap (Politis and Romano, 1992), with 400 replications per version.
- **Robustness:** a forest that adds the change in official reserves (sample from 2017).

## Main results (sample Jan 2015 – Oct 2026)

| | All years equal | Recent-weighted |
|---|---|---|
| Brent coefficient in logit (p-value) | 0.21 (0.88) | 3.05 (0.02) |
| Oil share of crash risk: logit | 3% | 54% |
| Oil share of crash risk: forest | 41% | 65% |
| Brent rise at which crash risk doubles (forest) | +46% | +44% |

- Before 2022, oil spikes never coincided with a crash (0 of 15 spike months). From 2022 they did in 3 of 8 (38%), against 6% of other months (Fisher p = 0.03).
- With recent weighting, each 10% rise in Brent multiplies the odds of a crash by about 1.34.
- The confidence intervals are wide, because the data contain only 10 crash months. The results support the hedge's logic without proving it.

All figures are in `outputs/run_log.txt` and `outputs/summary.json`.

## Files

```
egp_crash_models.py   the model (data loading, logit, forest, bootstrap, charts)
data/                 input data (see sources below)
outputs/              tables (CSV), summary.json, run_log.txt and charts (PNG)
```

## How to run

```bash
pip install -r requirements.txt
python egp_crash_models.py > outputs/run_log.txt
```

All paths are relative to the script, so it runs on any machine. The run takes about 10–15 minutes, mostly for the bootstrap. The random seed is fixed, so the results are reproducible.

## Data sources

All the data are free and public:

| File | Series | Source |
|---|---|---|
| `cbe_exchange_rates_historical.xlsx` | USD/EGP buy and sell, daily | Central Bank of Egypt, Exchange Rates Historical |
| `cbe_overnight_rates.xlsx` | Overnight deposit rate | Central Bank of Egypt, MPC decisions |
| `brent_MCOILBRENTEU.csv` | Brent crude, monthly average | FRED, series MCOILBRENTEU (source: EIA) |
| `vix_VIXCLS.csv` | VIX, daily | FRED, series VIXCLS (source: Cboe) |
| `us2y_GS2.csv` | US 2-year Treasury yield | FRED, series GS2 |
| `imf_irfcl_reserves.csv` | Egypt official reserve assets | IMF, International Reserves and Foreign Currency Liquidity |

To update the data, download newer versions from the same pages, keeping the same file names, and change `END` in the script.

## Limitations

- There are only 10 crash months, so every estimate is uncertain. The bootstrap intervals are the honest guide.
- Before March 2024, the official rate was managed and moved in large one-off devaluations, so "crashes" were partly policy decisions.
- The model shows association, not proof of causation. Egypt can't move the price of Brent, which supports reading the link as running from oil to the pound.

## Disclaimer

This is a student project, not investment advice.
