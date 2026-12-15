# Central Bank Tracker

Tracking and forecasting monetary policy decisions with Python, starting with the Fed and extending to the ECB, the Central Bank of the Republic of Türkiye and Bank Al-Maghrib.

Built by Yassine Zouhair Idsidi as part of a macro and credit research portfolio, alongside CFA Level I.

## Why

My day job is maintaining market-infrastructure reference data, including central bank meeting calendars. This project goes one step further: from *when* a central bank meets to *what it is likely to do*.

## Notebooks

| # | Notebook | What it does |
|---|---|---|
| 01 | `01_real_rate_fred` | Pulls the fed funds rate and CPI from FRED and computes the US real policy rate |
| 02 | `02_euro_inflation` | Pulls euro area headline and core HICP from the ECB Data Portal and charts them against the 2% target |

## Forecast calls

Each call is committed before the meeting, so the timestamp proves it came first. Scored afterwards with a Brier score against market pricing.

| Meeting | My call | Market | Outcome | Note |
|---|---|---|---|---|
| ECB, 17 Dec 2026 | Hold 10% / +25 bp 90% / +50 bp 0% | ~7 / 93 / 0 | Pending | [notes/2026-12_ecb_note.md](notes/2026-12_ecb_note.md) |
| BoE, 17 Dec 2026 | Hold 15% / +25 bp 85% / +50 bp 0% | ~10 / 90 / 0 | Pending | [notes/2026-12_boe_note.md](notes/2026-12_boe_note.md) |

## Roadmap

- [x] US real policy rate (FRED)
- [ ] ECB deposit rate vs euro-area HICP (inflation chart done; policy rate next)
- [ ] CBRT policy rate vs Turkish inflation
- [ ] Bank Al-Maghrib policy rate
- [ ] Meeting calendar + simple hold/hike/cut forecast

## Run it

Open a notebook in Colab using the badge. Notebook 01 needs a free FRED API key as a Colab secret named `FRED_API_KEY`. Notebook 02 uses the ECB Data Portal, which needs no key.

## Learning log

See [LEARNING_LOG.md](LEARNING_LOG.md).
