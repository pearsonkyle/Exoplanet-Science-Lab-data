# Kepler-314

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271052158 | 10 | 30 min, 2 min | 163,952 | 2458683 to 2460559 |
| Kepler | kplr006616218 | 13 | 29 min, 59 s | 257,934 | 2454965 to 2456424 |

## Kepler-314 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 101 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 258 | folded (SNR 21.1) | — | 0.00822 +0.00025 −0.00027 | 88.83 +0.77 −0.93 | 0.175 +0.134 −0.115 | 8.49 +0.21 −0.21 | 2.188 +0.055 −0.057 | 68 +4 −4 | ok, 189 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 279 transits folded at one period: T0 2455694.79793 ± 0.00172, P 2.4610355 ± 0.00001 d, 75.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-314 b folded, Kepler](figures/Kepler-314_b_kepler_fold.svg)

## Kepler-314 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | folded (SNR 10.5) | — | 0.02764 +0.00162 −0.00164 | 88.30 +0.79 −0.56 | 0.458 +0.142 −0.213 | 15.44 +0.58 −0.46 | 2.701 +0.201 −0.230 | 764 +92 −88 | ok, 42 windows |
| Kepler | 105 | 105 | 3.19 | 0.02636 +0.00027 −0.00028 | 88.26 +0.30 −0.25 | 0.464 +0.051 −0.066 | 15.29 +0.53 −0.45 | 2.727 +0.016 −0.015 | 695 +15 −15 | ok, 105 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459619.37028 ± 0.00242, P 5.9604719 ± 0.0000266 d, 798 ppm in the fold.

**All missions on one line:** 105 times over 3.9 yr; T0 2455858.364528 ± 0.000243, P 5.96040136 ± 4.0e-6 d; χ²ᵣ 1.782, scatter 5.122 min (median error 3.19 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -225.5 ± 655 ms/yr (ΔBIC 4.443).

![O − C of Kepler-314 c](figures/Kepler-314_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-314 c folded, TESS](figures/Kepler-314_c_tess_fold.svg)

![Kepler-314 c folded, Kepler](figures/Kepler-314_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-314 b, Kepler-314 c subtracted; 163,341 points over 1875.84 d, white noise 3338 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.42. Listed: 92.88372 d (3745 ppm, SNR 15.88, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.88372 d | 3745 | 5.95 | 15.88 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.8σ; odd/even depths differ by 12.8σ (1095 and 7191 ppm): an eclipsing binary at 185.7674 d?) |
| 78.91708 d | 3297 | 5.95 | 14.53 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 3.8σ (894 and 3593 ppm): an eclipsing binary at 157.8342 d?) |
| 80.12454 d | 3286 | 5.95 | 14.31 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.2σ; odd/even depths differ by 13.6σ (847 and 7197 ppm): an eclipsing binary at 160.2491 d?) |
| 96.34945 d | 3685 | 3.89 | 13.84 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.1σ; odd/even depths differ by 14.2σ (812 and 8651 ppm): an eclipsing binary at 192.6989 d?) |
| 71.30246 d | 3889 | 3.62 | 13.79 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.7σ; odd/even depths differ by 14.1σ (816 and 8794 ppm): an eclipsing binary at 142.6049 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-314 b, Kepler-314 c subtracted; 256,453 points over 1459.45 d, white noise 83.56 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.35131 d | 137.5 | 7.55 | 10.96 | 7 | candidate (one transit deviates (epoch 7, 2.9σ; another planet's transit or a gap's edge?)) |
| 99.18632 d | 192.9 | 3.24 | 9.484 | 7 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 25.4; odd/even depths differ by 8.3σ; odd/even depths differ by 7.3σ (50 and 355 ppm): an eclipsing binary at 198.3726 d?) |
| 11.88802 d | 35.03 | 9.1 | 8.467 | 55 | alias (inconsistent depths: χ²/dof 3.6) |
| 30.76648 d | 49.64 | 12.7 | 8.063 | 19 | alias (one transit deviates (epoch 8, 4.7σ; another planet's transit or a gap's edge?)) |
| 61.48164 d | 107.4 | 6.93 | 7.999 | 7 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

