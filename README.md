# Central Bank Tracker

Tracking and forecasting monetary policy decisions with Python, starting with the Fed and extending to the ECB, the Central Bank of the Republic of Türkiye and Bank Al-Maghrib.

## Why

My day job is maintaining market-infrastructure reference data, including central bank meeting calendars. This project goes one step further: from *when* a central bank meets to *what it is likely to do*.

## Notebooks

| # | Notebook | What it does |
|---|---|---|
| 01 | `01_real_rate_fred` | Pulls the fed funds rate and CPI from FRED and computes the US real policy rate |

## Roadmap

- [x] US real policy rate (FRED)
- [ ] ECB deposit rate vs euro-area HICP
- [ ] CBRT policy rate vs Turkish inflation
- [ ] Bank Al-Maghrib policy rate
- [ ] Meeting calendar + simple hold/hike/cut forecast

## Run it

Open a notebook in Colab using the badge, then add a free FRED API key as a Colab secret named `FRED_API_KEY`.
