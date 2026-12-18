# Kepler-1363

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27990682 | 4 | 2 min | 67,569 | 2460368 to 2460584 |
| Kepler | kplr011414465 | 15 | 29 min | 56,201 | 2454965 to 2456424 |

## Kepler-1363 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 397 | folded (SNR 16.3) | — | 0.01478 +0.00053 −0.00053 | 89.00 +0.69 −0.89 | 0.192 +0.160 −0.132 | 10.93 +0.36 −0.38 | 2.034 +0.075 −0.076 | 218 +16 −16 | ok, 394 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 426 transits folded at one period: T0 2455695.70843 ± 0.00167, P 2.9419409 ± 0.0000116 d, 210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1363 b folded, Kepler](figures/Kepler-1363_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1363 b subtracted; 67,245 points over 216.641 d, white noise 25510 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6604892 d | 5382 | 0.316 | 6.751 | 140 | candidate |
| 0.5081211 d | 2978 | 0.627 | 6.057 | 186 | alias |
| 1.219156 d | 6522 | 0.3 | 5.96 | 78 | candidate |
| 1.321039 d | 6476 | 0.334 | 5.917 | 70 | alias |
| 0.76219 d | 3470 | 0.659 | 5.871 | 123 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1363 b subtracted; 56,009 points over 1459.45 d, white noise 454.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.22023 d | 249 | 5.33 | 7.141 | 20 | threshold (one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?)) |
| 2.526528 d | 85.02 | 1.41 | 5.952 | 387 | candidate (inconsistent depths: χ²/dof 1.3) |
| 0.5421812 d | 85.26 | 0.292 | 5.95 | 0 |  (0 transits with data) |
| 1.766841 d | 78.42 | 1.02 | 5.666 | 42 | candidate |
| 1.329256 d | 89.37 | 0.57 | 5.561 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

