# Kepler-619

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659212 | 3 | 2 min | 46,640 | 2460480 to 2460559 |
| Kepler | kplr010973664 | 19 | 29 min, 59 s | 201,192 | 2454965 to 2456424 |

## Kepler-619 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 33.8) | — | 0.02569 +0.00062 −0.00074 | 88.06 +0.48 −0.37 | 0.496 +0.069 −0.105 | 14.60 +0.73 −0.64 | 2.541 +0.060 −0.053 | 660 +32 −37 | ok, 209 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 249 transits folded at one period: T0 2455696.93053 ± 0.0019, P 5.4042586 ± 0.0000244 d, 727 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-619 b folded, Kepler](figures/Kepler-619_b_kepler_fold.svg)

## Kepler-619 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 1033 | folded (SNR 22.7) | — | 0.01229 +0.00137 −0.00127 | 85.36 +2.75 −2.40 | 0.433 +0.215 −0.262 | 5.38 +0.24 −0.24 | 1.563 +0.148 −0.197 | 151 +35 −30 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1092 transits folded at one period: T0 2455694.17428 ± 0.00124, P 1.2084650 ± 0.00000356 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-619 c folded, Kepler](figures/Kepler-619_c_kepler_fold.svg)

## Kepler-619 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 27.5) | — | 0.07546 +0.03258 −0.02394 | 87.60 +0.15 −0.14 | 1.011 +0.042 −0.035 | 24.27 +1.09 −1.11 | 1.362 +0.095 −0.103 | 5694 +5977 −3040 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455688.60677 ± 0.000856, P 11.6789417 ± 0.0000237 d, 1070 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-619 d folded, Kepler](figures/Kepler-619_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-619 b, Kepler-619 c, Kepler-619 d subtracted; 46,378 points over 79.3183 d, white noise 16510 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56674 d | 6669 | 7.69 | 9.553 | 5 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.7σ (11283 and 3210 ppm): an eclipsing binary at 27.1335 d?) |
| 23.07141 d | 5826 | 8.09 | 9.051 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.4σ (11503 and 1868 ppm): an eclipsing binary at 46.1428 d?) |
| 19.7087 d | 7102 | 6.5 | 8.679 | 4 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.4σ (12265 and 3473 ppm): an eclipsing binary at 39.4174 d?) |
| 11.54093 d | 4464 | 8.01 | 8.354 | 6 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 2, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (1829 and 5896 ppm): an eclipsing binary at 23.0819 d?) |
| 12.40744 d | 4215 | 8.21 | 7.474 | 5 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 2, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.9σ (1410 and 6153 ppm): an eclipsing binary at 24.8149 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-619 b, Kepler-619 c, Kepler-619 d subtracted; 200,445 points over 1459.46 d, white noise 259 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9908781 d | 62.44 | 9.78 | 10.69 | 1278 | threshold (inconsistent depths: χ²/dof 1.8) |
| 1.547925 d | 50.99 | 17.2 | 9.265 | 829 | threshold (inconsistent depths: χ²/dof 2.0) |
| 1.088986 d | 55.59 | 8.19 | 8.315 | 1158 | threshold (inconsistent depths: χ²/dof 1.6) |
| 1.981731 d | 66.64 | 9.52 | 7.962 | 640 | alias (inconsistent depths: χ²/dof 1.8) |
| 1.360989 d | 54.91 | 9.18 | 7.753 | 925 | threshold (inconsistent depths: χ²/dof 1.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

