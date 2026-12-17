# Kepler-534

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27847148 | 12 | 30 min, 10 min, 3 min, 2 min | 126,432 | 2458683 to 2460584 |
| Kepler | kplr011568987 | 32 | 29 min, 59 s | 1,021,835 | 2454965 to 2456424 |

## Kepler-534 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | 75 | 8.02 | 0.02119 +0.00029 −0.00031 | 89.53 +0.31 −0.25 | 0.228 +0.110 −0.148 | 27.98 +0.59 −0.83 | 4.335 +0.040 −0.034 | 449 +12 −13 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler fit: 38 of 75 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 75 times over 3.9 yr; T0 2455722.719507 ± 0.000700, P 15.95996529 ± 2.7e-5 d; χ²ᵣ 1.458, scatter 10.31 min (median error 8.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6300 ± 4270 ms/yr (ΔBIC 1.145).

![O − C of Kepler-534 b](figures/Kepler-534_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-534 b folded, Kepler](figures/Kepler-534_b_kepler_fold.svg)

## Kepler-534 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 19) | — | 0.00976 +0.00044 −0.00038 | 88.93 +0.62 −0.51 | 0.311 +0.138 −0.178 | 16.60 +0.48 −0.51 | 3.249 +0.127 −0.138 | 95 +9 −7 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 186 transits folded at one period: T0 2455691.93421 ± 0.00298, P 7.3786416 ± 0.0000522 d, 94.1 ppm in the fold.

Kepler fit: 83 of 166 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-534 c folded, Kepler](figures/Kepler-534_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-534 b, Kepler-534 c subtracted; 125,750 points over 1900.97 d, white noise 4446 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.53241 d | 181100 | 0.364 | 16.96 | 0 |  (0 transits with data) |
| 87.44354 d | 3938 | 3.51 | 8.003 | 3 | candidate |
| 89.34968 d | 5686 | 2.51 | 7.921 | 2 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 12, 4.1σ; another planet's transit or a gap's edge?)) |
| 59.07977 d | 3010 | 3.81 | 7.516 | 4 | candidate |
| 94.02418 d | 7510 | 2.12 | 7.315 | 2 | candidate (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-534 b, Kepler-534 c subtracted; 1,018,679 points over 1459.45 d, white noise 682 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.13767 d | 82.06 | 3.51 | 8.757 | 45 | threshold |
| 95.30636 d | 130.2 | 3.44 | 7.355 | 13 | alias (one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?)) |
| 54.27571 d | 89.32 | 3.91 | 7.322 | 24 | alias |
| 13.56921 d | 45.27 | 3.28 | 6.592 | 90 | alias (odd/even depths differ by 5.6σ; odd/even depths differ by 5.0σ (84 and 15 ppm): an eclipsing binary at 27.1384 d?) |
| 3.00861 d | 32.01 | 1.27 | 6.213 | 337 | candidate (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

