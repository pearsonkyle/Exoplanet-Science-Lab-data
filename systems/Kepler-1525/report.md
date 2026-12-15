# Kepler-1525

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290033595 | 13 | 30 min, 10 min, 3 min, 2 min | 112,605 | 2458683 to 2460559 |
| Kepler | kplr011760860 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-1525 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 131 | not recovered (fold SNR 4.61) | — | — | — | — | — | — | — | not run |
| Kepler | 564 | folded (SNR 31.8) | — | 0.01103 +0.00399 −0.00305 | 83.98 +2.95 −1.27 | 0.798 +0.149 −0.391 | 7.56 +0.27 −0.25 | 1.517 +0.725 −0.613 | 122 +104 −58 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 600 transits folded at one period: T0 2455689.51758 ± 0.00175, P 2.4165973 ± 0.00000994 d, 71.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1525 b folded, Kepler](figures/Kepler-1525_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1525 b subtracted; 111,987 points over 1875.84 d, white noise 2265 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.20574 d | 372500 | 0.42 | 149.8 | 0 | threshold (0 transits with data) |
| 81.04082 d | 347400 | 0.42 | 149.8 | 0 | alias (0 transits with data) |
| 83.98461 d | 108100 | 0.352 | 114.9 | 2 | alias (one transit deviates (epoch 9, 74.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 89.2σ; odd/even depths differ by 139.8σ (267434 and 334 ppm): an eclipsing binary at 167.9692 d?) |
| 94.52912 d | 170200 | 0.352 | 97.84 | 1 | alias (1 transit with data) |
| 55.98949 d | 73800 | 0.352 | 95.07 | 2 | alias (odd/even depths differ by 81.0σ (107146 and 347 ppm): an eclipsing binary at 111.9790 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1525 b subtracted; 65,049 points over 1470.42 d, white noise 93.88 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.326058 d | 18.49 | 0.602 | 6.065 | 0 |  (0 transits with data) |
| 34.92773 d | 62.37 | 1.28 | 6.001 | 24 | candidate |
| 2.226108 d | 25.62 | 0.437 | 5.483 | 0 |  (0 transits with data) |
| 0.7989578 d | 14.88 | 0.433 | 5.339 | 0 |  (0 transits with data) |
| 2.264445 d | 17.65 | 0.808 | 5.152 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

