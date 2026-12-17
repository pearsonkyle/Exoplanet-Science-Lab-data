# Kepler-285

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26416742 | 2 | 2 min | 33,669 | 2460507 to 2460559 |
| Kepler | kplr010730034 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-285 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 508 | folded (SNR 22.2) | — | 0.01470 +0.00096 −0.00084 | 88.06 +1.28 −1.19 | 0.315 +0.185 −0.208 | 9.30 +0.36 −0.36 | 2.078 +0.102 −0.163 | 216 +29 −24 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 548 transits folded at one period: T0 2455694.50804 ± 0.00179, P 2.6338500 ± 0.0000112 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-285 b folded, Kepler](figures/Kepler-285_b_kepler_fold.svg)

## Kepler-285 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 213 | folded (SNR 13.1) | — | 0.01229 +0.00049 −0.00049 | 89.42 +0.40 −0.57 | 0.163 +0.161 −0.113 | 16.01 +0.67 −0.55 | 2.920 +0.127 −0.150 | 151 +12 −12 | ok, 211 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 234 transits folded at one period: T0 2455693.47443 ± 0.00278, P 6.1866622 ± 0.0000408 d, 147 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-285 c folded, Kepler](figures/Kepler-285_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-285 b, Kepler-285 c subtracted; 33,506 points over 52.6539 d, white noise 20180 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5881484 d | 7702 | 0.145 | 6.141 | 77 | candidate |
| 0.5003532 d | 4518 | 0.257 | 5.293 | 94 | candidate |
| 6.587948 d | 9486 | 0.769 | 5.262 | 7 | candidate |
| 1.666078 d | 5375 | 0.581 | 5.153 | 28 | candidate |
| 0.9028477 d | 5169 | 0.339 | 5.078 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-285 b, Kepler-285 c subtracted; 64,624 points over 1459.45 d, white noise 370.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.69632 d | 298 | 1.8 | 6.485 | 22 | candidate |
| 2.468166 d | 53.87 | 1.6 | 5.368 | 531 | alias |
| 1.801773 d | 53.08 | 1.09 | 5.156 | 148 | candidate |
| 0.683708 d | 47.89 | 0.485 | 5.035 | 0 |  (0 transits with data) |
| 0.6506236 d | 58.71 | 0.305 | 5.027 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

