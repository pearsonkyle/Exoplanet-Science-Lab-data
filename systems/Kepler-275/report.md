# Kepler-275

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137634395 | 1 | 2 min | 17,326 | 2460313 to 2460340 |
| Kepler | kplr003447722 | 27 | 29 min, 59 s | 680,365 | 2454965 to 2456424 |

## Kepler-275 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 13) | — | 0.01539 +0.00077 −0.00068 | 89.02 +0.63 −0.72 | 0.268 +0.172 −0.172 | 15.37 +0.68 −0.83 | 4.968 +0.198 −0.190 | 237 +24 −21 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455696.78879 ± 0.0043, P 10.3006551 ± 0.000105 d, 206 ppm in the fold.

Kepler fit: 63 of 125 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-275 b folded, Kepler](figures/Kepler-275_b_kepler_fold.svg)

## Kepler-275 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.22) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 24.6) | — | 0.02128 +0.00057 −0.00056 | 89.19 +0.52 −0.48 | 0.298 +0.149 −0.185 | 21.00 +0.86 −1.23 | 5.711 +0.119 −0.101 | 453 +24 −23 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 86 transits folded at one period: T0 2455696.46472 ± 0.0046, P 16.0881562 ± 0.000176 d, 459 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-275 c folded, Kepler](figures/Kepler-275_c_kepler_fold.svg)

## Kepler-275 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.06) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 14) | — | 0.01898 +0.00071 −0.00074 | 89.37 +0.32 −0.25 | 0.396 +0.128 −0.195 | 35.86 +2.09 −2.03 | 7.152 +0.188 −0.277 | 360 +28 −28 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455691.53174 ± 0.00516, P 35.6741281 ± 0.000437 d, 375 ppm in the fold.

**Timing:** no transit could be timed one by one.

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

