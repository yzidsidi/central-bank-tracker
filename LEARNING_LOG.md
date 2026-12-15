# Learning log

One line per session: what I learned.

- **25 Nov 2026:** Set up Colab and a FRED API key (stored in Secrets). Pulled the Fed funds rate. Learned variables, cells and monthly averages.
- **26 Nov 2026:** Turned CPI into YoY inflation with `pct_change(12)`, computed the real rate, plotted it since 2015. Learned loose vs tight policy.
- **30 Nov – 1 Dec 2026:** Published to GitHub. Found the missing October 2025 CPI with `isna()`, fixed it with `fill_method=None`. Corrected my October 2026 figure: a gap had silently turned a 12-month change into 13 months.
- **9–11 Dec 2026:** Practice Fed call (10/60/30, not committed before the meeting). The Fed hiked 25 bp. Learned how markets weigh inflation, jobs and officials' signals, consensus vs surprise, and the Brier score.
- **15 Dec 2026:** Made my first dated ECB call (10/90/0). Learned headline vs core inflation, how markets price rate odds (OIS, €STR futures), and why central banks look at forecasts, not just today's data.
- **15 Dec 2026 (later):** Committed my BoE call (15/85/0) before UK CPI. Learned that UK CPI uses the same HICP method as the euro area, why the BoE rate sits above the ECB's (stickier UK inflation and wages, different starting points), and compared real rates: UK +0.4% (slightly tight) vs euro area -1.2% (still loose). UK November CPI (16 Dec) pending.
