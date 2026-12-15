# Kepler-159

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005640085 | 30 | 29 min, 59 s | 1,053,565 | 2454965 to 2456424 |

## Kepler-159 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 106 | folded (SNR 51.7) | — | 0.03142 +0.00049 −0.00048 | 88.66 +0.16 −0.14 | 0.585 +0.039 −0.049 | 25.03 +0.90 −0.90 | 2.632 +0.033 −0.030 | 987 +31 −30 | ok, 104 windows |

Kepler: too shallow to time transit by transit; all 119 transits folded at one period: T0 2455690.80379 ± 0.00228, P 10.1396237 ± 0.0000548 d, 900 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-159 b folded, Kepler](figures/Kepler-159_b_kepler_fold.svg)

## Kepler-159 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 26 | 25 | 6.84 | 0.04078 +0.00085 −0.00092 | 89.69 +0.13 −0.09 | 0.354 +0.083 −0.141 | 66.40 +2.51 −2.51 | 4.920 +0.056 −0.069 | 1663 +70 −74 | ok, 25 windows |

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: Short cadence binned to 300 s in 16 windows (the model integrates over the longer exposure).

**All missions on one line:** 25 times over 3.9 yr; T0 2455681.354168 ± 0.021200, P 43.58270791 ± 2.1e-3 d; χ²ᵣ 468.7, scatter 134.1 min (median error 6.84 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 43599 d, half-amplitude 829500 ± 35200 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.03e-11 (near the sampling: an alias is possible).

![O − C of Kepler-159 c](figures/Kepler-159_c_oc.svg)

**Velocities:** no velocities.

![Kepler-159 c folded, Kepler](figures/Kepler-159_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-159 b, Kepler-159 c subtracted; 1,050,483 points over 1459.46 d, white noise 1660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.14277 d | 203.6 | 9.04 | 8.707 | 14 | residue (inconsistent depths: χ²/dof 4.9) |
| 58.28286 d | 196.1 | 6.18 | 7.825 | 19 | threshold (inconsistent depths: χ²/dof 6.0; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (299 and 106 ppm): an eclipsing binary at 116.5657 d?) |
| 92.34627 d | 248.8 | 6.9 | 7.603 | 11 | candidate (inconsistent depths: χ²/dof 9.7) |
| 14.78052 d | 204.4 | 1.61 | 7.464 | 69 | threshold (one transit deviates (epoch 34, 6.2σ; another planet's transit or a gap's edge?)) |
| 16.4663 d | 124.3 | 3.58 | 6.941 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

