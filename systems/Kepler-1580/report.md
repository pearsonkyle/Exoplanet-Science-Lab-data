# Kepler-1580

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120688631 | 10 | 30 min, 2 min | 143,535 | 2458683 to 2460533 |
| Kepler | kplr006026924 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1580 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 10.2) | — | 0.00789 +0.00041 −0.00041 | 89.39 +0.37 −0.36 | 0.303 +0.161 −0.186 | 28.19 +1.10 −1.23 | 14.681 +0.562 −0.685 | 62 +7 −6 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455651.52804 ± 0.0154, P 56.6456058 ± 0.0021 d, 59.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1580 b folded, Kepler](figures/Kepler-1580_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1580 b subtracted; 142,873 points over 1849.75 d, white noise 3487 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.04329 d | 1110 | 9.17 | 7.524 | 3 | alias (single event: one transit carries 65% of the SNR²) |
| 72.94648 d | 1135 | 5.98 | 7.289 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 99.05109 d | 1157 | 10.9 | 7.135 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 64.4921 d | 1292 | 6.6 | 7.054 | 3 | alias (single event: one transit carries 66% of the SNR²) |
| 48.51874 d | 828.7 | 9.18 | 6.86 | 5 | alias (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1580 b subtracted; 50,458 points over 1437.38 d, white noise 96.97 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.89628 d | 72.56 | 5 | 5.435 | 11 | candidate |
| 8.878264 d | 17.66 | 7.87 | 5.434 | 121 | candidate |
| 81.04854 d | 62.26 | 6.76 | 5.426 | 11 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 2, 4.6σ; another planet's transit or a gap's edge?)) |
| 42.34373 d | 63.37 | 2.5 | 5.301 | 26 | alias |
| 25.62238 d | 36.27 | 4.72 | 5.229 | 42 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

