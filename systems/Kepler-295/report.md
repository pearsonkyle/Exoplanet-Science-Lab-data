# Kepler-295

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164890864 | 4 | 2 min | 64,338 | 2460313 to 2460559 |
| Kepler | kplr009006449 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-295 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 16) | — | 0.01062 +0.00037 −0.00039 | 85.95 +0.49 −0.47 | 0.667 +0.049 −0.055 | 9.46 +0.45 −0.44 | 7.771 +0.256 −0.214 | 113 +8 −8 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455692.40994 ± 0.00625, P 12.6447252 ± 0.000188 d, 99.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-295 b folded, Kepler](figures/Kepler-295_b_kepler_fold.svg)

## Kepler-295 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 11.4) | — | 0.01087 +0.00044 −0.00041 | 86.73 +0.28 −0.29 | 0.769 +0.029 −0.032 | 13.44 +0.69 −0.66 | 8.045 +0.173 −0.192 | 118 +10 −9 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 68 transits folded at one period: T0 2455697.18492 ± 0.00754, P 21.5261819 ± 0.000385 d, 86.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-295 c folded, Kepler](figures/Kepler-295_c_kepler_fold.svg)

## Kepler-295 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.58) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 11.2) | — | 0.01538 +0.00104 −0.00091 | 87.05 +0.16 −0.18 | 0.932 +0.011 −0.012 | 18.10 +0.94 −0.89 | 5.757 +0.324 −0.291 | 236 +33 −27 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455704.56411 ± 0.00471, P 33.8844377 ± 0.000379 d, 144 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-295 d folded, Kepler](figures/Kepler-295_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-295 b, Kepler-295 c, Kepler-295 d subtracted; 64,000 points over 246.343 d, white noise 12450 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.2251 d | 6474 | 5.48 | 7.68 | 2 | untested (single event: one transit carries 61% of the SNR²) |
| 52.97855 d | 11670 | 2.83 | 6.031 | 3 | untested (single event: one transit carries 54% of the SNR²) |
| 19.66372 d | 6843 | 1.17 | 5.629 | 4 | candidate (single event: one transit carries 80% of the SNR²) |
| 35.07921 d | 6742 | 1.51 | 5.521 | 3 | unstable (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (3623 and 13816 ppm): an eclipsing binary at 70.1584 d?) |
| 10.87051 d | 2993 | 2.92 | 5.409 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-295 b, Kepler-295 c, Kepler-295 d subtracted; 64,555 points over 1459.45 d, white noise 220.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.38308 d | 133.4 | 1.63 | 6.245 | 43 | candidate |
| 10.42363 d | 117.1 | 0.704 | 6.141 | 0 |  (0 transits with data) |
| 5.984658 d | 51 | 1.67 | 5.458 | 216 | alias |
| 4.058059 d | 43.01 | 1.6 | 5.449 | 315 | candidate |
| 3.766546 d | 48.8 | 1.14 | 5.414 | 107 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

