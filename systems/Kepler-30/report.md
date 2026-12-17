# Kepler-30

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003832474 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Kepler-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 43 | not recovered (fold SNR 5.65) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.65; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-30 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 20 | 20 | 1.09 | 0.13254 +0.00087 −0.00077 | 89.72 +0.03 −0.03 | 0.375 +0.033 −0.034 | 74.87 +0.88 −0.96 | 6.635 +0.022 −0.023 | 17566 +232 −204 | ok, 20 windows |

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**All missions on one line:** 20 times over 3.6 yr; T0 2455861.114958 ± 0.003730, P 60.32590437 ± 6.4e-4 d; χ²ᵣ 450.4, scatter 24.63 min (median error 1.09 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 983.43 d, half-amplitude 31.74 ± 0.366 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 7.08e-7.

![O − C of Kepler-30 c](figures/Kepler-30_c_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 22 times over 14.86 yr (Kepler 20, TESS 2): dP/dt 6217 ± 24500 ms/yr (ΔBIC 3.027). No flag.

![All published times of Kepler-30 c](figures/Kepler-30_c_baseline.svg)

![Kepler-30 c folded, Kepler](figures/Kepler-30_c_kepler_fold.svg)

## Kepler-30 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 7 | 3.24 | 0.09122 +0.00127 −0.00107 | 89.92 +0.05 −0.06 | 0.174 +0.143 −0.120 | 132.72 +2.36 −4.32 | 8.918 +0.078 −0.079 | 8321 +233 −193 | ok, 7 windows |

**All missions on one line:** 7 times over 3.1 yr; T0 2455560.062430 ± 0.014200, P 143.21292793 ± 5.0e-3 d; χ²ᵣ 258.6, scatter 46.91 min (median error 3.24 min). Flags: excess scatter.

![O − C of Kepler-30 d](figures/Kepler-30_d_oc.svg)

**Velocities:** no velocities.

![Kepler-30 d folded, Kepler](figures/Kepler-30_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-30 b, Kepler-30 c, Kepler-30 d subtracted; 1,286,569 points over 1459.46 d, white noise 2526 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.49612 d | 371.9 | 4.59 | 11.15 | 44 | residue (inconsistent depths: χ²/dof 10.4) |
| 73.06947 d | 495 | 4.45 | 8.95 | 16 | unstable (inconsistent depths: χ²/dof 10.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (650 and 301 ppm): an eclipsing binary at 146.1389 d?) |
| 14.7479 d | 221 | 4.24 | 8.932 | 88 | alias (inconsistent depths: χ²/dof 5.8; odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (386 and 68 ppm): an eclipsing binary at 29.4958 d?) |
| 88.4716 d | 483.4 | 4.74 | 8.637 | 14 | unstable (inconsistent depths: χ²/dof 12.2) |
| 9.832224 d | 152.9 | 4.94 | 8.281 | 128 | alias (inconsistent depths: χ²/dof 4.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

