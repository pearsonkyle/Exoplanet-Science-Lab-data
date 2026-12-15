# Kepler-1864

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394172692 | 9 | 30 min, 2 min | 147,769 | 2458683 to 2460559 |
| Kepler | kplr006198182 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1864 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 349 | folded (SNR 15.9) | — | 0.00565 +0.00018 −0.00018 | 89.04 +0.64 −0.80 | 0.174 +0.133 −0.115 | 10.28 +0.29 −0.32 | 2.838 +0.075 −0.076 | 32 +2 −2 | ok, 336 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 376 transits folded at one period: T0 2455690.08245 ± 0.00237, P 3.8815058 ± 0.0000216 d, 31.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1864 b folded, Kepler](figures/Kepler-1864_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1864 b subtracted; 147,173 points over 1875.82 d, white noise 2623 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.40571 d | 2079 | 1.48 | 6.603 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 98.92552 d | 2024 | 1.92 | 6.601 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 93.51813 d | 1235 | 2.69 | 6.593 | 3 | candidate |
| 62.34542 d | 1235 | 2.69 | 6.593 | 3 | alias |
| 52.5432 d | 1259 | 2.48 | 6.219 | 3 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1864 b subtracted; 65,026 points over 1470.42 d, white noise 65.14 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.74516 d | 55.53 | 7.29 | 9.036 | 15 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 9.4; odd/even transits offset by -163.1 min (4.2σ): an eccentric eclipsing binary at 181.4903 d?) |
| 81.53152 d | 37.39 | 11.1 | 8.345 | 17 | threshold (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 1, 8.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.190, 93% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 38.89221 d | 26.85 | 8.65 | 7.476 | 35 | threshold (inconsistent depths: χ²/dof 6.5) |
| 5.177871 d | 16.34 | 2.84 | 7.025 | 267 | residue (inconsistent depths: χ²/dof 1.6) |
| 0.9043633 d | 8.512 | 1.14 | 5.818 | 472 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

