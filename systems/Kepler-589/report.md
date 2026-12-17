# Kepler-589

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123129910 | 10 | 2 min | 167,380 | 2459391 to 2460559 |
| Kepler | kplr010513530 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-589 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 36.5) | — | 0.02317 +0.00046 −0.00048 | 89.67 +0.22 −0.24 | 0.187 +0.129 −0.125 | 32.25 +0.77 −0.90 | 3.929 +0.062 −0.076 | 537 +22 −22 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455699.78023 ± 0.00338, P 16.5496752 ± 0.000133 d, 557 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-589 b folded, Kepler](figures/Kepler-589_b_kepler_fold.svg)

## Kepler-589 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 381 | folded (SNR 10.7) | — | 0.01054 +0.00048 −0.00050 | 88.82 +0.77 −0.84 | 0.237 +0.164 −0.154 | 11.55 +0.41 −0.36 | 2.273 +0.080 −0.106 | 111 +10 −10 | ok, 350 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 410 transits folded at one period: T0 2455694.24898 ± 0.00189, P 3.5246649 ± 0.0000158 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-589 c folded, Kepler](figures/Kepler-589_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-589 b, Kepler-589 c subtracted; 166,605 points over 1168.55 d, white noise 14010 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.77057 d | 5092 | 5.19 | 7.33 | 4 | candidate |
| 46.33909 d | 6315 | 1.35 | 6.022 | 6 | candidate |
| 6.152155 d | 2788 | 0.93 | 5.474 | 37 | candidate |
| 11.51327 d | 1948 | 2.79 | 5.197 | 23 | candidate |
| 17.6906 d | 2451 | 2.97 | 5.019 | 13 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-589 b, Kepler-589 c subtracted; 64,588 points over 1459.45 d, white noise 352.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.490635 d | 120.4 | 0.836 | 5.333 | 0 |  (0 transits with data) |
| 6.255632 d | 96.36 | 1.05 | 5.314 | 29 | candidate |
| 2.742273 d | 94.32 | 0.456 | 5.183 | 0 |  (0 transits with data) |
| 0.6758556 d | 61.23 | 0.272 | 5.145 | 0 |  (0 transits with data) |
| 0.864743 d | 78.38 | 0.207 | 5.112 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

