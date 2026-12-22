# Kepler-267

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269357457 | 9 | 2 min, 3 min | 153,612 | 2459420 to 2460584 |
| Kepler | kplr010166274 | 21 | 29 min, 59 s | 524,820 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 28.89 ppt. ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-267 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 293 | folded (SNR 45.6) | — | 0.03373 +0.00079 −0.00088 | 87.76 +0.35 −0.34 | 0.559 +0.061 −0.069 | 14.25 +0.57 −0.57 | 1.567 +0.040 −0.045 | 1138 +54 −59 | ok, 293 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 324 transits folded at one period: T0 2455695.63045 ± 0.00136, P 3.3537315 ± 0.0000108 d, 1070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.993 +0.597 −0.529 g/cm³, every a/R★ from it): Rp/R★ 0.03259 +0.00140 −0.00141, i 87.84 +0.47 −0.40°, b 0.545 +0.084 −0.111, a/R★ 14.37 +0.55 −0.53.

**Velocities:** no velocities.

![Kepler-267 b folded, Kepler](figures/Kepler-267_b_kepler_fold.svg)

## Kepler-267 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 1.62) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 38.5) | — | 0.04293 +0.00104 −0.00086 | 87.88 +0.11 −0.11 | 0.851 +0.014 −0.016 | 22.99 +0.83 −0.79 | 1.378 +0.032 −0.031 | 1843 +90 −73 | ok, 144 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 160 transits folded at one period: T0 2455694.09441 ± 0.00111, P 6.8774421 ± 0.0000181 d, 1440 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 51 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.993 +0.597 −0.529 g/cm³, every a/R★ from it): Rp/R★ 0.04333 +0.00115 −0.00102, i 87.91 +0.12 −0.12°, b 0.849 +0.016 −0.018, a/R★ 23.20 +0.89 −0.85.

**Velocities:** no velocities.

![Kepler-267 c folded, Kepler](figures/Kepler-267_c_kepler_fold.svg)

## Kepler-267 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 24.7) | — | 0.03966 +0.00100 −0.00096 | 89.32 +0.06 −0.06 | 0.704 +0.036 −0.035 | 59.35 +2.45 −2.30 | 2.798 +0.071 −0.063 | 1573 +80 −76 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455702.65443 ± 0.00226, P 28.4647660 ± 0.000153 d, 1340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.993 +0.597 −0.529 g/cm³, every a/R★ from it): Rp/R★ 0.03950 +0.00090 −0.00098, i 89.32 +0.06 −0.05°, b 0.708 +0.032 −0.037, a/R★ 59.80 +2.30 −2.19.

**Velocities:** no velocities.

![Kepler-267 d folded, Kepler](figures/Kepler-267_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-267 b, Kepler-267 c, Kepler-267 d subtracted; 152,982 points over 1164.34 d, white noise 29270 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.70308 d | 2907 | 4.11 | 7.484 | 63 | unstable |
| 52.87502 d | 11990 | 2.48 | 6.754 | 6 | candidate |
| 26.43759 d | 8523 | 2.46 | 5.788 | 8 | alias (odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (960 and 12399 ppm): an eclipsing binary at 52.8752 d?) |
| 1.520352 d | 1988 | 2.37 | 5.614 | 150 | candidate |
| 3.040657 d | 4394 | 0.884 | 5.291 | 74 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-267 b, Kepler-267 c, Kepler-267 d subtracted; 523,567 points over 1459.46 d, white noise 681.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.76554 d | 545.9 | 1.38 | 6.405 | 21 | candidate |
| 80.6146 d | 527.8 | 2.67 | 5.801 | 11 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 13, 4.3σ; another planet's transit or a gap's edge?)) |
| 77.1757 d | 524 | 2.43 | 5.66 | 13 | alias |
| 74.26201 d | 428.4 | 2.82 | 5.353 | 15 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |
| 10.99142 d | 166.7 | 2.56 | 5.099 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-267 b, Kepler-267 c, Kepler-267 d subtracted; 676,761 points over 5619.82 d, white noise 3004 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.39963 d | 654.4 | 2 | 5.937 | 12 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 11, 5.2σ; another planet's transit or a gap's edge?)) |
| 80.61445 d | 530.2 | 2.68 | 5.843 | 13 | candidate (single event: one transit carries 52% of the SNR²) |
| 77.17588 d | 543.9 | 2.24 | 5.626 | 16 | candidate |
| 65.32834 d | 595.6 | 1.47 | 5.559 | 19 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 17, 5.4σ; another planet's transit or a gap's edge?)) |
| 74.26224 d | 440.2 | 2.83 | 5.516 | 20 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

