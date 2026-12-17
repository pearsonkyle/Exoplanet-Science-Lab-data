# Kepler-335

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272085033 | 4 | 2 min | 73,249 | 2460313 to 2460559 |
| Kepler | kplr009101496 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-335 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.3) | — | — | — | — | — | — | — | not run |
| Kepler | 203 | folded (SNR 35.7) | — | 0.01564 +0.00030 −0.00032 | 85.65 +0.39 −0.42 | 0.705 +0.034 −0.039 | 9.28 +0.42 −0.42 | 3.961 +0.089 −0.067 | 244 +10 −10 | ok, 199 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 221 transits folded at one period: T0 2455694.02187 ± 0.00331, P 6.5622659 ± 0.0000516 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-335 b folded, Kepler](figures/Kepler-335_b_kepler_fold.svg)

## Kepler-335 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.94) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 12.6) | — | 0.01194 +0.00058 −0.00057 | 89.64 +0.22 −0.21 | 0.278 +0.153 −0.170 | 44.25 +1.75 −1.72 | 11.313 +0.444 −0.541 | 143 +14 −13 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455660.95906 ± 0.00953, P 67.8444326 ± 0.00153 d, 150 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-335 c folded, Kepler](figures/Kepler-335_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-335 b, Kepler-335 c subtracted; 72,907 points over 246.344 d, white noise 12590 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 3.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.1282 d | 4006 | 4.69 | 5.38 | 6 | candidate |
| 3.100136 d | 2206 | 1.21 | 4.983 | 32 | candidate |
| 4.476305 d | 2832 | 0.969 | 4.972 | 22 | candidate |
| 1.0067 d | 1191 | 1.45 | 4.936 | 99 | candidate |
| 1.813756 d | 2061 | 0.653 | 4.723 | 56 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-335 b, Kepler-335 c subtracted; 64,594 points over 1459.45 d, white noise 183.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.06782 d | 69.69 | 4.5 | 6.174 | 50 | candidate |
| 3.491998 d | 40.25 | 1.42 | 5.915 | 322 | candidate |
| 99.28011 d | 94.23 | 7.73 | 5.695 | 15 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (32 and 157 ppm): an eclipsing binary at 198.5602 d?) |
| 4.422461 d | 31.38 | 2.31 | 5.116 | 301 | candidate |
| 5.503278 d | 45.4 | 1.14 | 4.871 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

