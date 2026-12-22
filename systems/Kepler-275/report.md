# Kepler-275

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137634395 | 1 | 2 min | 17,326 | 2460313 to 2460340 |
| Kepler | kplr003447722 | 27 | 29 min, 59 s | 680,365 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 49.42 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-275 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 13.1) | — | 0.01543 +0.00076 −0.00073 | 89.02 +0.66 −0.69 | 0.261 +0.168 −0.172 | 15.32 +0.71 −0.72 | 4.985 +0.189 −0.188 | 238 +24 −22 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455696.78879 ± 0.0042, P 10.3005638 ± 0.000103 d, 210 ppm in the fold.

Kepler fit: 63 of 125 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.688 +0.098 −0.102 g/cm³, every a/R★ from it): Rp/R★ 0.01730 +0.00344 −0.00277, i 87.51 +1.54 −0.73°, b 0.679 +0.187 −0.415, a/R★ 15.68 +0.71 −0.82.

**Velocities:** no velocities.

![Kepler-275 b folded, Kepler](figures/Kepler-275_b_kepler_fold.svg)

## Kepler-275 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.38) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 24.6) | — | 0.02146 +0.00055 −0.00056 | 89.16 +0.52 −0.46 | 0.309 +0.142 −0.186 | 21.13 +0.86 −1.23 | 5.655 +0.104 −0.096 | 461 +24 −24 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 86 transits folded at one period: T0 2455696.46472 ± 0.0046, P 16.0881562 ± 0.000176 d, 459 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 31 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.688 +0.098 −0.102 g/cm³, every a/R★ from it): Rp/R★ 0.02231 +0.00097 −0.00101, i 89.15 +0.54 −0.46°, b 0.314 +0.148 −0.193, a/R★ 21.11 +0.96 −1.10.

**Velocities:** no velocities.

![Kepler-275 c folded, Kepler](figures/Kepler-275_c_kepler_fold.svg)

## Kepler-275 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.12) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 14) | — | 0.01900 +0.00070 −0.00077 | 89.37 +0.33 −0.27 | 0.394 +0.134 −0.198 | 35.85 +2.09 −2.36 | 7.145 +0.196 −0.247 | 361 +27 −29 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455691.53174 ± 0.00516, P 35.6741281 ± 0.000437 d, 375 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.688 +0.098 −0.102 g/cm³, every a/R★ from it): Rp/R★ 0.01986 +0.00135 −0.00119, i 89.37 +0.36 −0.34°, b 0.395 +0.202 −0.225, a/R★ 35.90 +1.63 −1.88.

**Velocities:** no velocities.

![Kepler-275 d folded, Kepler](figures/Kepler-275_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-275 b, Kepler-275 c, Kepler-275 d subtracted; 17,215 points over 26.6622 d, white noise 40640 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.414064 d | 20750 | 4.12 | 7.17 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.8σ (38351 and 14841 ppm): an eclipsing binary at 16.8281 d?) |
| 0.7397452 d | 6935 | 3.66 | 6.894 | 32 | alias |
| 6.673272 d | 21000 | 3.69 | 6.57 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 2, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.2σ (11984 and 40481 ppm): an eclipsing binary at 13.3465 d?) |
| 8.113399 d | 22390 | 4.39 | 6.516 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (37937 and 6482 ppm): an eclipsing binary at 16.2268 d?) |
| 7.389704 d | 19870 | 3.63 | 6.121 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (40801 and 9974 ppm): an eclipsing binary at 14.7794 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-275 b, Kepler-275 c, Kepler-275 d subtracted; 678,543 points over 1459.46 d, white noise 618.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.70274 d | 387.6 | 2.58 | 7.172 | 20 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 16, 12.3σ; another planet's transit or a gap's edge?)) |
| 95.59851 d | 384 | 3.2 | 6.432 | 14 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 10, 10.3σ; another planet's transit or a gap's edge?)) |
| 52.616 d | 304.6 | 2.96 | 6.002 | 22 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 19, 6.1σ; another planet's transit or a gap's edge?)) |
| 2.334604 d | 158.1 | 0.387 | 5.835 | 185 | alias |
| 1.342276 d | 132.2 | 0.297 | 5.646 | 330 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-275 b, Kepler-275 c, Kepler-275 d subtracted; 696,068 points over 5375.01 d, white noise 637.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.37825 d | 444 | 3.22 | 6.749 | 12 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 10, 10.2σ; another planet's transit or a gap's edge?)) |
| 99.83465 d | 521.9 | 1.78 | 6.406 | 13 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 10, 13.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (245 and 806 ppm): an eclipsing binary at 199.6693 d?) |
| 52.6165 d | 313.5 | 2.73 | 6.029 | 23 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 19, 6.1σ; another planet's transit or a gap's edge?)) |
| 41.75471 d | 210 | 3.8 | 5.789 | 31 | alias |
| 22.04307 d | 138.4 | 4.43 | 5.597 | 57 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

