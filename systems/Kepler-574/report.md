# Kepler-574

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406952542 | 7 | 2 min | 110,831 | 2460313 to 2460584 |
| Kepler | kplr012834874 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-574 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 48.9) | — | 0.02313 +0.00047 −0.00059 | 88.97 +0.54 −0.39 | 0.337 +0.108 −0.172 | 18.72 +0.82 −0.85 | 3.005 +0.070 −0.043 | 535 +22 −27 | ok, 177 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455695.33217 ± 0.00258, P 7.6588019 ± 0.000047 d, 555 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-574 b folded, Kepler](figures/Kepler-574_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-574 b subtracted; 110,185 points over 271.471 d, white noise 14370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.39665 d | 7565 | 4.15 | 7.195 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 27.30784 d | 5695 | 2.99 | 6.931 | 4 | candidate (single event: one transit carries 65% of the SNR²) |
| 59.75855 d | 6054 | 2.58 | 6.598 | 4 | candidate |
| 51.41591 d | 5790 | 3.39 | 6.44 | 3 | candidate (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (10058 and 3746 ppm): an eclipsing binary at 102.8318 d?) |
| 4.447549 d | 2663 | 1.19 | 5.949 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-574 b subtracted; 64,574 points over 1459.45 d, white noise 334.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.62731 d | 118 | 1.49 | 5.356 | 91 | candidate |
| 0.8095336 d | 54.25 | 0.397 | 5.302 | 0 |  (0 transits with data) |
| 1.741359 d | 66.39 | 0.508 | 5.018 | 0 |  (0 transits with data) |
| 4.787136 d | 82.87 | 0.837 | 4.835 | 0 |  (0 transits with data) |
| 2.572079 d | 50.37 | 1.15 | 4.728 | 175 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

