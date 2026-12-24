# Kepler-84

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170646917 | 4 | 2 min | 74,004 | 2460313 to 2460559 |
| Kepler | kplr005301750 | 27 | 29 min, 59 s | 680,366 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 30.4 ppt. ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-84 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 147 | folded (SNR 31.7) | — | 0.02016 +0.00078 −0.00072 | 87.00 +0.83 −0.91 | 0.665 +0.098 −0.130 | 12.71 +1.56 −1.51 | 4.061 +0.124 −0.117 | 407 +32 −28 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455696.01685 ± 0.00358, P 8.7258662 ± 0.0000741 d, 365 ppm in the fold.

Kepler fit: 73 of 146 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.655 +0.127 −0.135 g/cm³, every a/R★ from it): Rp/R★ 0.01951 +0.00133 −0.00126, i 88.43 +0.97 −0.86°, b 0.374 +0.178 −0.224, a/R★ 13.81 +0.84 −1.02 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-84 b folded, Kepler](figures/Kepler-84_b_kepler_fold.svg)

## Kepler-84 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 29.2) | — | 0.02027 +0.00075 −0.00070 | 87.89 +0.54 −0.62 | 0.626 +0.097 −0.116 | 16.90 +1.80 −1.81 | 4.690 +0.101 −0.095 | 411 +31 −28 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455689.63111 ± 0.00383, P 12.8828457 ± 0.000117 d, 388 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 35 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.655 +0.127 −0.135 g/cm³, every a/R★ from it): Rp/R★ 0.01888 +0.00115 −0.00126, i 88.23 +0.57 −0.49°, b 0.556 +0.107 −0.156, a/R★ 17.91 +1.09 −1.32 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-84 c folded, Kepler](figures/Kepler-84_c_kepler_fold.svg)

## Kepler-84 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 296 | folded (SNR 14.9) | — | 0.01123 +0.00079 −0.00074 | 86.14 +1.80 −1.77 | 0.546 +0.152 −0.240 | 7.95 +0.77 −0.92 | 3.437 +0.309 −0.212 | 126 +18 −16 | ok, 148 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 320 transits folded at one period: T0 2455695.05139 ± 0.00268, P 4.2245363 ± 0.0000269 d, 139 ppm in the fold.

Kepler fit: 148 of 295 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.655 +0.127 −0.135 g/cm³, every a/R★ from it): Rp/R★ 0.01333 +0.00211 −0.00201, i 87.00 +2.11 −1.89°, b 0.443 +0.272 −0.311, a/R★ 8.52 +0.52 −0.63 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-84 d folded, Kepler](figures/Kepler-84_d_kepler_fold.svg)

## Kepler-84 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 21.3) | — | 0.02188 +0.00067 −0.00075 | 88.40 +0.28 −0.31 | 0.772 +0.053 −0.068 | 27.73 +2.98 −2.94 | 5.079 +0.121 −0.094 | 479 +30 −32 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455691.42262 ± 0.00445, P 27.4346084 ± 0.000289 d, 382 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.655 +0.127 −0.135 g/cm³, every a/R★ from it): Rp/R★ 0.01958 +0.00114 −0.00117, i 88.62 +0.20 −0.21°, b 0.712 +0.056 −0.068, a/R★ 29.64 +1.80 −2.19 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-84 e folded, Kepler](figures/Kepler-84_e_kepler_fold.svg)

## Kepler-84 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.1) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | folded (SNR 11.9) | — | 0.01743 +0.00089 −0.00085 | 88.86 +0.19 −0.28 | 0.759 +0.069 −0.068 | 38.09 +3.75 −4.89 | 6.089 +0.232 −0.219 | 304 +32 −29 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455706.12098 ± 0.00523, P 44.5515982 ± 0.000553 d, 255 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.655 +0.127 −0.135 g/cm³, every a/R★ from it): Rp/R★ 0.01790 +0.00130 −0.00145, i 89.07 +0.20 −0.18°, b 0.668 +0.072 −0.126, a/R★ 40.95 +2.48 −3.03 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-84 f folded, Kepler](figures/Kepler-84_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-84 b, Kepler-84 c, Kepler-84 d, Kepler-84 e, Kepler-84 f subtracted; 73,681 points over 246.345 d, white noise 31880 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.058646 d | 10530 | 1.01 | 6.793 | 19 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 7.6σ; another planet's transit or a gap's edge?)) |
| 20.19576 d | 13680 | 2.28 | 6.347 | 6 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?)) |
| 0.6844595 d | 1669 | 5.75 | 6.265 | 155 | candidate (one transit deviates (epoch 41, -8.0σ; another planet's transit or a gap's edge?)) |
| 11.08058 d | 13380 | 1.13 | 6.047 | 9 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 7.0σ; another planet's transit or a gap's edge?)) |
| 3.378965 d | 7021 | 0.957 | 5.487 | 30 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-84 b, Kepler-84 c, Kepler-84 d, Kepler-84 e, Kepler-84 f subtracted; 678,601 points over 1459.46 d, white noise 370.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Listed: 99.74232 d (693.4 ppm, SNR 13.16, 12 transits); 90.73737 d (575.4 ppm, SNR 11.29, 13 transits); 77.32004 d (460.2 ppm, SNR 10.63, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.74232 d | 693.4 | 2.29 | 13.16 | 12 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 81.0) |
| 90.73737 d | 575.4 | 2.29 | 11.29 | 13 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 27.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.3σ (777 and 336 ppm): an eclipsing binary at 181.4747 d?) |
| 77.32004 d | 460.2 | 2.55 | 10.63 | 17 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.4σ (971 and 141 ppm): an eclipsing binary at 154.6401 d?) |
| 49.87139 d | 375.4 | 2.39 | 10.08 | 24 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 42.1; odd/even depths differ by 8.5σ; odd/even depths differ by 8.1σ (63 and 679 ppm): an eclipsing binary at 99.7428 d?) |
| 33.24476 d | 278.5 | 2.33 | 9.238 | 38 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 25.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-84 b, Kepler-84 c, Kepler-84 d, Kepler-84 e, Kepler-84 f subtracted; 752,293 points over 5594.7 d, white noise 382.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.73693 d | 686.8 | 2.29 | 12.92 | 12 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 79.1; odd/even transits offset by 26.3 min (3.6σ): an eccentric eclipsing binary at 199.4739 d?) |
| 49.87154 d | 378 | 2.39 | 10.12 | 26 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 38.7; odd/even depths differ by 8.3σ; odd/even depths differ by 8.0σ (62 and 673 ppm): an eclipsing binary at 99.7431 d?) |
| 77.32022 d | 433.1 | 2.55 | 9.915 | 17 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 23.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.5σ (900 and 142 ppm): an eclipsing binary at 154.6404 d?) |
| 33.2586 d | 273.3 | 2.09 | 8.678 | 40 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 24.0) |
| 32.55496 d | 268 | 2.25 | 8.644 | 38 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 32, 28.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (128 and 391 ppm): an eclipsing binary at 65.1099 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
