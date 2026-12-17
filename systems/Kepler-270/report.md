# Kepler-270

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123417308 | 7 | 30 min, 10 min, 2 min, 3 min | 43,181 | 2458683 to 2460367 |
| Kepler | kplr008410727 | 16 | 29 min, 59 s | 103,395 | 2454965 to 2456424 |

## Kepler-270 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 23.3) | — | 0.01233 +0.00030 −0.00031 | 89.40 +0.41 −0.44 | 0.182 +0.127 −0.124 | 17.33 +0.45 −0.45 | 5.002 +0.126 −0.106 | 152 +8 −7 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455691.39130 ± 0.00432, P 11.4761304 ± 0.000118 d, 145 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-270 b folded, Kepler](figures/Kepler-270_b_kepler_fold.svg)

## Kepler-270 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 9.92) | — | 0.00992 +0.00047 −0.00048 | 89.54 +0.31 −0.31 | 0.239 +0.148 −0.163 | 29.51 +1.14 −1.05 | 6.317 +0.309 −0.215 | 98 +10 −9 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455699.81191 ± 0.00671, P 25.2632442 ± 0.000402 d, 81.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-270 c folded, Kepler](figures/Kepler-270_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-270 b, Kepler-270 c subtracted; 42,899 points over 1684.07 d, white noise 6815 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.2224 d | 28540 | 2.47 | 14.94 | 2 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, 7.6σ; another planet's transit or a gap's edge?)) |
| 69.1668 d | 28540 | 2.47 | 14.94 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 24, 7.6σ; another planet's transit or a gap's edge?)) |
| 61.4816 d | 28540 | 2.47 | 14.94 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 27, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ; odd/even depths differ by 9.8σ (51894 and 13527 ppm): an eclipsing binary at 122.9632 d?) |
| 46.1112 d | 28540 | 2.47 | 14.94 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 36, 7.6σ; another planet's transit or a gap's edge?)) |
| 99.36849 d | 24950 | 2.47 | 13.82 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 16, 8.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-270 b, Kepler-270 c subtracted; 103,086 points over 1459.45 d, white noise 189.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.226599 d | 60.53 | 0.555 | 5.976 | 9 | candidate |
| 5.319184 d | 40.13 | 1.47 | 5.057 | 229 | alias |
| 6.429781 d | 35.7 | 2 | 4.803 | 198 | alias |
| 1.425223 d | 23.17 | 0.993 | 4.654 | 41 | candidate |
| 3.940055 d | 29.76 | 1.7 | 4.653 | 311 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

