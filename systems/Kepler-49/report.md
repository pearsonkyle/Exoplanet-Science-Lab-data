# Kepler-49

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137555411 | 4 | 2 min | 72,985 | 2460313 to 2460559 |
| Kepler | kplr005364071 | 39 | 29 min, 59 s | 1,414,224 | 2454965 to 2456424 |

## Kepler-49 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 174 | 158 | 6 | 0.03900 +0.00052 −0.00046 | 89.38 +0.38 −0.33 | 0.234 +0.113 −0.138 | 21.52 +0.46 −0.70 | 2.588 +0.022 −0.020 | 1521 +41 −36 | ok, 158 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 120 windows (the model integrates over the longer exposure).

**All missions on one line:** 158 times over 4.0 yr; T0 2455774.098961 ± 0.000495, P 7.20386851 ± 9.2e-6 d; χ²ᵣ 2.442, scatter 10.21 min (median error 6 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 363.8 d, half-amplitude 9.598 ± 0.696 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 4e-21.

![O − C of Kepler-49 b](figures/Kepler-49_b_oc.svg)

**Velocities:** no velocities.

![Kepler-49 b folded, Kepler](figures/Kepler-49_b_kepler_fold.svg)

## Kepler-49 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | folded (SNR 44.8) | — | 0.03356 +0.00071 −0.00070 | 88.74 +0.12 −0.12 | 0.625 +0.037 −0.041 | 28.34 +0.95 −1.00 | 2.422 +0.039 −0.041 | 1126 +48 −47 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455690.35739 ± 0.0018, P 10.9127706 ± 0.0000466 d, 1070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-49 c folded, Kepler](figures/Kepler-49_c_kepler_fold.svg)

## Kepler-49 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 482 | folded (SNR 50.7) | — | 0.02644 +0.00070 −0.00072 | 87.34 +0.47 −0.42 | 0.508 +0.058 −0.075 | 10.92 +0.42 −0.39 | 1.613 +0.033 −0.036 | 699 +37 −38 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 517 transits folded at one period: T0 2455693.07112 ± 0.00139, P 2.5765695 ± 0.00000848 d, 680 ppm in the fold.

Kepler fit: 94 of 373 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-49 d folded, Kepler](figures/Kepler-49_d_kepler_fold.svg)

## Kepler-49 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 21.9) | — | 0.02850 +0.00080 −0.00082 | 88.92 +0.07 −0.07 | 0.767 +0.024 −0.027 | 40.62 +1.45 −1.26 | 2.394 +0.068 −0.069 | 812 +46 −46 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455699.51235 ± 0.00201, P 18.5961421 ± 0.0000889 d, 628 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-49 e folded, Kepler](figures/Kepler-49_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-49 b, Kepler-49 c, Kepler-49 d, Kepler-49 e subtracted; 72,619 points over 246.344 d, white noise 22680 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.931537 d | 6606 | 1.69 | 5.963 | 11 | unstable |
| 10.88604 d | 7269 | 1.26 | 5.292 | 9 | residue |
| 3.831914 d | 5739 | 0.665 | 5.214 | 27 | alias |
| 1.745925 d | 3379 | 0.868 | 5.186 | 59 | unstable |
| 3.4991 d | 4393 | 0.939 | 4.909 | 29 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-49 b, Kepler-49 c, Kepler-49 d, Kepler-49 e subtracted; 1,410,764 points over 1459.46 d, white noise 2002 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Listed: 85.17115 d (868.2 ppm, SNR 12.58, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17115 d | 868.2 | 1.72 | 12.58 | 16 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 40.3) |
| 89.85678 d | 1044 | 1.16 | 11.23 | 11 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 56.6; odd/even depths differ by 5.0σ; odd/even depths differ by 4.7σ (624 and 1506 ppm): an eclipsing binary at 179.7136 d?) |
| 66.8902 d | 821.7 | 1.24 | 10.91 | 18 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 14, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.2σ (426 and 1204 ppm): an eclipsing binary at 133.7804 d?) |
| 92.79414 d | 1215 | 1.28 | 10.51 | 7 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 10, 20.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 5.7σ (557 and 1939 ppm): an eclipsing binary at 185.5883 d?) |
| 56.37388 d | 606.2 | 1.38 | 9.529 | 22 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

