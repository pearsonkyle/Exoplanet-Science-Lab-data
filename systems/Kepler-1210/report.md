# Kepler-1210

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26750065 | 2 | 2 min | 33,433 | 2460507 to 2460559 |
| Kepler | kplr010863608 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1210 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | folded (SNR 15) | — | 0.01689 +0.00089 −0.00100 | 88.01 +0.81 −0.57 | 0.652 +0.104 −0.213 | 18.73 +2.53 −2.15 | 2.551 +0.287 −0.147 | 285 +31 −33 | ok, 154 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 176 transits folded at one period: T0 2455713.32491 ± 0.00202, P 8.0712702 ± 0.0000398 d, 265 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1210 b folded, Kepler](figures/Kepler-1210_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1210 b subtracted; 33,272 points over 52.654 d, white noise 33180 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.14521 d | 15050 | 2.29 | 5.813 | 3 | candidate (single event: one transit carries 77% of the SNR²) |
| 1.074426 d | 9521 | 0.34 | 5.582 | 46 | candidate |
| 9.576398 d | 9749 | 2.85 | 5.425 | 5 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 0.5046927 d | 5439 | 0.404 | 5.02 | 95 | candidate |
| 1.766347 d | 13150 | 0.241 | 5.004 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1210 b subtracted; 62,944 points over 1421.2 d, white noise 436.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.619226 d | 127.9 | 0.95 | 6.857 | 0 |  (0 transits with data) |
| 66.10197 d | 320 | 2.5 | 6.638 | 20 | candidate |
| 10.85803 d | 125.4 | 2.05 | 5.727 | 121 | candidate |
| 11.83519 d | 129.7 | 2.11 | 5.72 | 109 | candidate |
| 7.239207 d | 147.3 | 0.973 | 5.678 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

