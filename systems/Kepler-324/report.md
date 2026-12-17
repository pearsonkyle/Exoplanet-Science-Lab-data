# Kepler-324

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243271716 | 10 | 2 min | 165,967 | 2459391 to 2460559 |
| Kepler | kplr011601584 | 15 | 29 min, 59 s | 164,505 | 2454965 to 2456415 |

## KOI-1831 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 9.97) | — | 0.01155 +0.00072 −0.00072 | 89.63 +0.21 −0.19 | 0.325 +0.163 −0.188 | 50.71 +1.83 −1.71 | 4.879 +0.288 −0.296 | 133 +17 −16 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455700.16747 ± 0.0049, P 34.2092994 ± 0.0004 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![KOI-1831 d folded, Kepler](figures/KOI-1831_d_kepler_fold.svg)

## Kepler-324 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 21.8) | — | 0.01225 +0.00035 −0.00035 | 89.23 +0.52 −0.56 | 0.170 +0.123 −0.115 | 12.79 +0.31 −0.37 | 2.596 +0.076 −0.054 | 150 +9 −9 | ok, 216 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455691.42360 ± 0.00226, P 4.3853839 ± 0.0000236 d, 154 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-324 b folded, Kepler](figures/Kepler-324_b_kepler_fold.svg)

## Kepler-324 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.45) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 8.67 | 0.02953 +0.00047 −0.00048 | 89.90 +0.07 −0.09 | 0.117 +0.100 −0.077 | 64.76 +1.10 −1.21 | 6.228 +0.091 −0.091 | 872 +28 −28 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.45; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.3 yr; T0 2455637.690651 ± 0.005340, P 51.81061387 ± 7.5e-4 d; χ²ᵣ 16.14, scatter 32.72 min (median error 8.67 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1712.6 d, half-amplitude 53.59 ± 17.1 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.16e-7 (near the sampling: an alias is possible).

![O − C of Kepler-324 c](figures/Kepler-324_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-324 c folded, Kepler](figures/Kepler-324_c_kepler_fold.svg)

## Kepler-324 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.7) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 16.3) | — | 0.01967 +0.00221 −0.00249 | 88.23 +0.10 −0.10 | 0.867 +0.024 −0.027 | 28.10 +0.89 −0.90 | 2.045 +0.129 −0.139 | 387 +92 −92 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455688.28951 ± 0.00107, P 13.9794454 ± 0.0000357 d, 294 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-324 e folded, Kepler](figures/Kepler-324_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-324 b, Kepler-324 c, Kepler-324 e, KOI-1831 d subtracted; 165,085 points over 1168.55 d, white noise 11320 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.17. Listed: 92.04286 d (12290 ppm, SNR 12.65, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.04286 d | 12290 | 3.13 | 12.65 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.0σ; another planet's transit or a gap's edge?)) |
| 78.66655 d | 12010 | 3.13 | 12.53 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (18822 and 5021 ppm): an eclipsing binary at 157.3331 d?) |
| 90.87445 d | 11010 | 3.71 | 12.33 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.2σ; another planet's transit or a gap's edge?)) |
| 95.75225 d | 10070 | 3.4 | 11.35 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 9.2σ (18061 and 2819 ppm): an eclipsing binary at 191.5045 d?) |
| 83.36948 d | 6815 | 3.4 | 10.52 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (8252 and 1850 ppm): an eclipsing binary at 166.7390 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-324 b, Kepler-324 c, Kepler-324 e, KOI-1831 d subtracted; 163,802 points over 1450.04 d, white noise 219.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.17984 d | 95.92 | 5.2 | 6.416 | 26 | residue (one transit deviates (epoch 35, 3.5σ; another planet's transit or a gap's edge?)) |
| 5.256856 d | 78.94 | 0.881 | 6.028 | 15 | residue |
| 3.221381 d | 72.34 | 0.583 | 5.658 | 25 | alias |
| 1.845401 d | 47.18 | 0.763 | 5.568 | 45 | alias |
| 0.8470321 d | 45.99 | 0.347 | 5.479 | 96 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

