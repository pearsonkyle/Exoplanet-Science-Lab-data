# Kepler-769

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137815803 | 1 | 2 min | 17,950 | 2460313 to 2460340 |
| Kepler | kplr003240158 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-769 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 33.4) | — | 0.01879 +0.00037 −0.00037 | 89.21 +0.54 −0.62 | 0.208 +0.148 −0.140 | 15.05 +0.35 −0.66 | 3.757 +0.052 −0.055 | 353 +14 −14 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455693.23040 ± 0.00321, P 7.4260545 ± 0.0000566 d, 360 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-769 b folded, Kepler](figures/Kepler-769_b_kepler_fold.svg)

## Kepler-769 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 9.49) | — | 0.01225 +0.00071 −0.00063 | 89.46 +0.38 −0.57 | 0.232 +0.257 −0.164 | 24.46 +1.85 −0.99 | 4.888 +0.257 −0.703 | 150 +18 −15 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455690.00751 ± 0.0047, P 15.9866589 ± 0.000178 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-769 c folded, Kepler](figures/Kepler-769_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-769 b, Kepler-769 c subtracted; 17,825 points over 26.6622 d, white noise 23730 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.499373 d | 6175 | 0.986 | 5.321 | 18 | alias |
| 9.581243 d | 6839 | 5.06 | 5.231 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 3.695762 d | 9067 | 1.13 | 5.21 | 7 | alias |
| 0.5347043 d | 4278 | 0.785 | 5.196 | 45 | candidate |
| 5.54659 d | 11480 | 1.15 | 5.02 | 4 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-769 b, Kepler-769 c subtracted; 64,602 points over 1459.45 d, white noise 367.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.22979 d | 112.7 | 3.75 | 7.982 | 104 | threshold |
| 26.459 d | 149.1 | 2.78 | 6.325 | 52 | alias |
| 39.69026 d | 133.4 | 4.38 | 6.034 | 36 | alias |
| 0.864031 d | 61.49 | 0.401 | 5.478 | 0 |  (0 transits with data) |
| 2.267755 d | 80.9 | 0.605 | 5.436 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

