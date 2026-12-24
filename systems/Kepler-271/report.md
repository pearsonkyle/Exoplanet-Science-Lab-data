# Kepler-271

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164414655 | 11 | 30 min, 2 min, 10 min, 3 min | 137,010 | 2458683 to 2460533 |
| Kepler | kplr008280511 | 18 | 29 min, 59 s | 157,148 | 2454954 to 2456424 |

## Kepler-271 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 29) | — | 0.01272 +0.00027 −0.00027 | 89.28 +0.45 −0.41 | 0.287 +0.136 −0.174 | 22.62 +0.80 −1.16 | 3.421 +0.045 −0.039 | 162 +7 −7 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 131 transits folded at one period: T0 2455687.87084 ± 0.00296, P 10.4354785 ± 0.0000727 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-271 b folded, Kepler](figures/Kepler-271_b_kepler_fold.svg)

## Kepler-271 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 20.9) | — | 0.01003 +0.00029 −0.00029 | 89.37 +0.43 −0.54 | 0.192 +0.158 −0.130 | 17.50 +0.65 −0.68 | 3.167 +0.126 −0.086 | 101 +6 −6 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 185 transits folded at one period: T0 2455687.60971 ± 0.00277, P 7.4108116 ± 0.0000484 d, 98.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-271 c folded, Kepler](figures/Kepler-271_c_kepler_fold.svg)

## Kepler-271 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 11.2) | — | 0.00710 +0.00033 −0.00031 | 88.85 +0.74 −0.80 | 0.289 +0.180 −0.187 | 14.12 +0.61 −0.66 | 2.725 +0.114 −0.172 | 50 +5 −4 | ok, 233 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 259 transits folded at one period: T0 2455687.67860 ± 0.00231, P 5.2497493 ± 0.0000285 d, 50.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-271 d folded, Kepler](figures/Kepler-271_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-271 b, Kepler-271 c, Kepler-271 d subtracted; 136,263 points over 1849.77 d, white noise 5711 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 74.3. Listed: 97.48107 d (344700 ppm, SNR 429.3, 2 transits); 61.24272 d (220600 ppm, SNR 228.1, 2 transits); 96.23918 d (230200 ppm, SNR 227.6, 2 transits); 13.72212 d (19900 ppm, SNR 119.5, 19 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.48107 d | 344700 | 4.53 | 429.3 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, -207.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 255.7σ; odd/even depths differ by 256.7σ (59819 and 494642 ppm): an eclipsing binary at 194.9621 d?) |
| 63.8525 d | 119700 | 4.53 | 249.7 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 93448.1; odd/even depths differ by 431.8σ; odd/even depths differ by 432.0σ (5542 and 494666 ppm): an eclipsing binary at 127.7050 d?) |
| 68.83249 d | 103900 | 4.53 | 229.8 | 4 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 64930.9; odd/even depths differ by 326.3σ; odd/even depths differ by 326.6σ (948 and 315947 ppm): an eclipsing binary at 137.6650 d?) |
| 61.24272 d | 220600 | 2.99 | 228.1 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, -111.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.4σ; odd/even depths differ by 135.9σ (314462 and 35391 ppm): an eclipsing binary at 122.4854 d?) |
| 96.23918 d | 230200 | 2.75 | 227.6 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, -111.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.4σ; odd/even depths differ by 136.4σ (36012 and 328237 ppm): an eclipsing binary at 192.4784 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-271 b, Kepler-271 c, Kepler-271 d subtracted; 156,764 points over 1470.42 d, white noise 139.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.45321 d | 55.68 | 4.27 | 8.941 | 75 | threshold |
| 21.72101 d | 72.3 | 2.81 | 8.345 | 58 | threshold |
| 43.44101 d | 74.37 | 4.53 | 7.471 | 28 | threshold |
| 4.090048 d | 28.34 | 2.62 | 7.297 | 314 | threshold |
| 8.726752 d | 34.04 | 3.37 | 6.818 | 147 | alias (odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6 and 62 ppm): an eclipsing binary at 17.4535 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
