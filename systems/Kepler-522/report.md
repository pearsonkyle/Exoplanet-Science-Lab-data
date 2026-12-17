# Kepler-522

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158657354 | 10 | 30 min, 2 min | 159,202 | 2458683 to 2460559 |
| Kepler | kplr008156120 | 40 | 29 min, 59 s | 1,414,682 | 2454954 to 2456424 |

## Kepler-522 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 8.05) | — | 0.03096 +0.00205 −0.00203 | 89.65 +0.25 −0.32 | 0.194 +0.171 −0.134 | 31.62 +1.27 −1.25 | 9.346 +0.408 −0.531 | 958 +131 −122 | ok, 6 windows |
| Kepler | 32 | folded (SNR 29) | — | 0.02903 +0.00079 −0.00085 | 89.79 +0.16 −0.21 | 0.112 +0.111 −0.083 | 30.14 +0.71 −0.69 | 9.958 +0.203 −0.204 | 843 +46 −49 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 11 transits folded at one period: T0 2459637.97627 ± 0.0131, P 38.5842935 ± 0.000931 d, 948 ppm in the fold.

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455702.35066 ± 0.00878, P 38.5846095 ± 0.000798 d, 921 ppm in the fold.

Kepler fit: 16 of 32 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-522 b folded, TESS](figures/Kepler-522_b_tess_fold.svg)

![Kepler-522 b folded, Kepler](figures/Kepler-522_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-522 b subtracted; 158,540 points over 1875.82 d, white noise 2865 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.69712 d | 2184 | 2.27 | 6.136 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 7.894723 d | 529.4 | 1.83 | 5.53 | 29 | candidate |
| 32.77501 d | 905.9 | 2.49 | 5.173 | 7 | candidate (single event: one transit carries 63% of the SNR²) |
| 4.253709 d | 427.1 | 1.17 | 5.11 | 55 | candidate |
| 21.53527 d | 560.2 | 4.04 | 4.968 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-522 b subtracted; 1,409,995 points over 1470.43 d, white noise 343.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.840349 d | 54 | 22.3 | 7.146 | 269 | threshold (inconsistent depths: χ²/dof 1.8) |
| 2.588403 d | 36.7 | 25.3 | 7.061 | 502 | alias (inconsistent depths: χ²/dof 1.6) |
| 2.469298 d | 38 | 19.2 | 6.524 | 526 | alias (inconsistent depths: χ²/dof 1.6) |
| 19.35532 d | 98.55 | 21.2 | 6.435 | 70 | alias (inconsistent depths: χ²/dof 2.4) |
| 63.54903 d | 175 | 22.5 | 6.353 | 20 | candidate (one transit deviates (epoch 7, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

