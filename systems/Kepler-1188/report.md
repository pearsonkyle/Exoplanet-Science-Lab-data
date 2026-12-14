# Kepler-1188

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164460740 | 3 | 2 min | 46,745 | 2460313 to 2460533 |
| Kepler | kplr007504778 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1188 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.85) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 18.1) | — | 0.01599 +0.00048 −0.00046 | 89.54 +0.33 −0.56 | 0.172 +0.188 −0.123 | 20.81 +0.94 −0.99 | 6.261 +0.165 −0.282 | 256 +16 −15 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455693.76580 ± 0.00538, P 17.1366955 ± 0.000219 d, 245 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1188 b folded, Kepler](figures/Kepler-1188_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1188 b subtracted; 46,449 points over 220.278 d, white noise 21090 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.59791 d | 9671 | 1.47 | 5.805 | 5 | candidate (single event: one transit carries 60% of the SNR²) |
| 9.059073 d | 6310 | 2.15 | 5.553 | 8 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (9765 and 2939 ppm): an eclipsing binary at 18.1181 d?) |
| 24.07218 d | 12680 | 1.35 | 5.539 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 15.85633 d | 13930 | 1.73 | 5.538 | 2 | unstable (single event: one transit carries 69% of the SNR²) |
| 11.37443 d | 9789 | 1.07 | 5.474 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1188 b subtracted; 64,592 points over 1459.45 d, white noise 367 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.40307 d | 110.3 | 1.27 | 6.447 | 142 | alias |
| 55.02155 d | 296.5 | 1.54 | 6.294 | 26 | candidate |
| 2.701538 d | 79.38 | 1.13 | 6.208 | 147 | candidate (odd/even depths differ by 3.4σ) |
| 2.976431 d | 151.8 | 0.31 | 6.073 | 0 |  (0 transits with data) |
| 9.335311 d | 125.3 | 1.28 | 5.517 | 85 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

