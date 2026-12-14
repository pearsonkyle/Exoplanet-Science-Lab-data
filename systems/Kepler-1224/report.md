# Kepler-1224

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120964116 | 7 | 30 min, 10 min, 2 min | 50,106 | 2458683 to 2460533 |
| Kepler | kplr002142522 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1224 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 17.1) | — | 0.00993 +0.00036 −0.00038 | 88.31 +0.35 −0.34 | 0.616 +0.073 −0.094 | 20.87 +1.44 −1.49 | 3.927 +0.112 −0.144 | 99 +7 −7 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 111 transits folded at one period: T0 2455686.50728 ± 0.00332, P 13.3235080 ± 0.000104 d, 87.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1224 b folded, Kepler](figures/Kepler-1224_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1224 b subtracted; 49,778 points over 1849.77 d, white noise 3222 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 31.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.02757 d | 179100 | 0.32 | 81.34 | 0 | threshold (0 transits with data) |
| 84.56597 d | 162000 | 0.32 | 77.69 | 0 | alias (0 transits with data) |
| 68.64263 d | 160300 | 0.32 | 76.81 | 0 | alias (0 transits with data) |
| 98.70474 d | 162400 | 0.32 | 76.57 | 0 | alias (0 transits with data) |
| 96.75776 d | 141200 | 0.447 | 71.3 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1224 b subtracted; 65,030 points over 1470.42 d, white noise 119.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.01701 d | 83.62 | 4.23 | 6.557 | 15 | candidate |
| 5.401455 d | 42.49 | 0.644 | 5.517 | 0 |  (0 transits with data) |
| 7.966789 d | 23.76 | 2.93 | 5.22 | 170 | candidate |
| 11.23261 d | 17.63 | 6.84 | 5.177 | 120 | candidate (inconsistent depths: χ²/dof 1.6) |
| 9.396818 d | 24.3 | 3.2 | 5.145 | 143 | alias (one transit deviates (epoch 60, -5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

