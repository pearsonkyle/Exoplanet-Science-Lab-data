# Kepler-664

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299033092 | 3 | 2 min | 46,106 | 2460480 to 2460559 |
| Kepler | kplr010854555 | 19 | 29 min, 59 s | 272,997 | 2455003 to 2456424 |

## Kepler-664 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 484 | folded (SNR 37.2) | — | 0.02507 +0.00108 −0.00102 | 85.21 +0.58 −0.59 | 0.727 +0.047 −0.057 | 8.68 +0.54 −0.47 | 1.611 +0.074 −0.067 | 628 +56 −50 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 520 transits folded at one period: T0 2455714.28632 ± 0.00141, P 2.5255938 ± 0.0000087 d, 530 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-664 b folded, Kepler](figures/Kepler-664_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-664 b subtracted; 45,839 points over 79.3181 d, white noise 32140 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.87978 d | 10450 | 5.29 | 6.125 | 3 | candidate |
| 14.43458 d | 8666 | 5.76 | 6.05 | 4 | candidate |
| 22.43419 d | 12720 | 3.07 | 5.686 | 3 | alias (single event: one transit carries 66% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (4391 and 18441 ppm): an eclipsing binary at 44.8684 d?) |
| 0.9683382 d | 9499 | 0.245 | 5.575 | 66 | candidate |
| 0.6083185 d | 6994 | 0.26 | 5.371 | 106 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-664 b subtracted; 272,258 points over 1421.2 d, white noise 482.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.18501 d | 318.3 | 4.1 | 6.721 | 16 | candidate |
| 0.619625 d | 73.66 | 0.433 | 5.564 | 245 | alias (inconsistent depths: χ²/dof 1.7) |
| 2.311534 d | 117.6 | 0.612 | 5.473 | 64 | unstable (inconsistent depths: χ²/dof 1.9) |
| 0.5798638 d | 102.2 | 0.191 | 5.301 | 257 | alias |
| 1.681107 d | 74.75 | 1.02 | 5.251 | 147 | alias (one transit deviates (epoch 366, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

