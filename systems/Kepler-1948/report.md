# Kepler-1948

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158489110 | 12 | 30 min, 2 min | 168,770 | 2458683 to 2460559 |
| Kepler | kplr010525049 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1948 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 12.8) | — | 0.01172 +0.00104 −0.00103 | 89.03 +0.19 −0.16 | 0.675 +0.077 −0.118 | 39.78 +2.57 −2.22 | 2.257 +0.201 −0.179 | 137 +25 −23 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455701.43700 ± 0.00187, P 15.5714209 ± 0.0000691 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1948 b folded, Kepler](figures/Kepler-1948_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1948 b subtracted; 167,964 points over 1875.84 d, white noise 6030 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.68518 d | 6823 | 1.34 | 6.953 | 1 |  (1 transit with data) |
| 78.67592 d | 4973 | 1.45 | 6.448 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 93.22416 d | 4276 | 1.13 | 6.269 | 3 | alias (single event: one transit carries 58% of the SNR²) |
| 74.57874 d | 3796 | 1.45 | 6.232 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 46.43409 d | 3069 | 1.21 | 6.166 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1948 b subtracted; 64,536 points over 1459.45 d, white noise 175.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.75712 d | 192.7 | 2.33 | 7.787 | 14 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 15, 6.8σ; another planet's transit or a gap's edge?)) |
| 8.581265 d | 83.21 | 0.799 | 6.691 | 0 |  (0 transits with data) |
| 12.74212 d | 60.77 | 2.23 | 6.583 | 104 | candidate (inconsistent depths: χ²/dof 2.8) |
| 14.12473 d | 49.32 | 3.18 | 6.263 | 100 | candidate (inconsistent depths: χ²/dof 2.2) |
| 7.601903 d | 50.13 | 1.72 | 6.222 | 174 | candidate (inconsistent depths: χ²/dof 2.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

