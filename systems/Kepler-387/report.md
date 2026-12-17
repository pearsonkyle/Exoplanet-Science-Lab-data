# Kepler-387

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158559417 | 4 | 2 min | 64,514 | 2460313 to 2460559 |
| Kepler | kplr009209624 | 19 | 29 min, 59 s | 201,194 | 2454965 to 2456424 |

## Kepler-387 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 14.8) | — | 0.00927 +0.00049 −0.00049 | 87.54 +0.79 −0.54 | 0.548 +0.105 −0.169 | 12.70 +0.46 −0.46 | 3.455 +0.331 −0.231 | 86 +9 −9 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455696.18929 ± 0.00264, P 6.7916272 ± 0.0000425 d, 85.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-387 b folded, Kepler](figures/Kepler-387_b_kepler_fold.svg)

## Kepler-387 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 11.1) | — | 0.00972 +0.00046 −0.00051 | 87.68 +0.21 −0.19 | 0.743 +0.037 −0.041 | 18.35 +0.76 −0.66 | 3.368 +0.160 −0.165 | 94 +9 −10 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455697.31411 ± 0.00322, P 11.8376890 ± 0.0000904 d, 79.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-387 c folded, Kepler](figures/Kepler-387_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-387 b, Kepler-387 c subtracted; 64,133 points over 246.344 d, white noise 10440 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.31222 d | 4925 | 4.21 | 7.153 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 54.05485 d | 9554 | 1.34 | 7.046 | 2 | untested (single event: one transit carries 55% of the SNR²) |
| 20.51184 d | 2794 | 5.58 | 6.529 | 5 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (1021 and 4704 ppm): an eclipsing binary at 41.0237 d?) |
| 13.94654 d | 2090 | 5.71 | 6.503 | 8 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.3) |
| 29.79627 d | 2872 | 4.51 | 5.95 | 4 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-387 b, Kepler-387 c subtracted; 200,424 points over 1459.46 d, white noise 172.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.490698 d | 33.33 | 0.617 | 5.48 | 66 | alias |
| 2.642178 d | 36 | 0.819 | 5.191 | 37 | candidate |
| 2.429877 d | 34.23 | 0.808 | 5.11 | 41 | alias |
| 0.7775836 d | 26.55 | 0.43 | 5.1 | 127 | alias |
| 4.164455 d | 36.22 | 1.17 | 5.035 | 125 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

