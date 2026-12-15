# Kepler-167

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003239945 | 33 | 29 min, 59 s | 1,076,906 | 2454965 to 2456424 |

## Kepler-167 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 287 | folded (SNR 55.2) | — | 0.01834 +0.00038 −0.00040 | 89.32 +0.47 −0.54 | 0.164 +0.125 −0.112 | 13.76 +0.29 −0.37 | 2.436 +0.057 −0.030 | 337 +14 −14 | ok, 91 windows |

Kepler: too shallow to time transit by transit; all 310 transits folded at one period: T0 2455695.59299 ± 0.00212, P 4.3931646 ± 0.0000221 d, 356 ppm in the fold.

Kepler fit: 91 of 272 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-167 b folded, Kepler](figures/Kepler-167_b_kepler_fold.svg)

## Kepler-167 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 171 | folded (SNR 43.5) | — | 0.01809 +0.00039 −0.00038 | 89.49 +0.35 −0.35 | 0.175 +0.114 −0.119 | 19.56 +0.43 −0.46 | 2.887 +0.053 −0.054 | 327 +14 −14 | ok, 84 windows |

Kepler: too shallow to time transit by transit; all 185 transits folded at one period: T0 2455692.87200 ± 0.0025, P 7.4061196 ± 0.000044 d, 332 ppm in the fold.

Kepler fit: 84 of 167 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-167 c folded, Kepler](figures/Kepler-167_c_kepler_fold.svg)

## Kepler-167 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 58 | folded (SNR 14.7) | — | 0.01396 +0.00073 −0.00077 | 89.12 +0.18 −0.12 | 0.626 +0.062 −0.128 | 40.58 +1.52 −1.46 | 3.265 +0.340 −0.178 | 195 +21 −21 | ok, 57 windows |

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455691.59134 ± 0.00272, P 21.8038584 ± 0.000141 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-167 d folded, Kepler](figures/Kepler-167_d_kepler_fold.svg)

## Kepler-167 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 3.62 | 0.12543 +0.00173 −0.00181 | 89.96 +0.01 −0.01 | 0.376 +0.063 −0.078 | 567.71 +15.33 −15.45 | 16.341 +0.139 −0.138 | 15733 +437 −450 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no useful velocities.

![Kepler-167 e folded, Kepler](figures/Kepler-167_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-167 b, Kepler-167 c, Kepler-167 d, Kepler-167 e subtracted; 1,073,716 points over 1459.46 d, white noise 1033 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.18592 d | 221.2 | 2.36 | 8.011 | 16 | threshold (inconsistent depths: χ²/dof 11.6) |
| 99.44734 d | 341.1 | 1.2 | 7.225 | 9 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 14, 12.7σ; another planet's transit or a gap's edge?)) |
| 52.159 d | 215.5 | 1.38 | 7.023 | 22 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 27, 15.4σ; another planet's transit or a gap's edge?)) |
| 21.29628 d | 81.41 | 3.2 | 6.748 | 62 | unstable (inconsistent depths: χ²/dof 4.2) |
| 80.93393 d | 149.3 | 3.48 | 6.5 | 15 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 11, 7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

