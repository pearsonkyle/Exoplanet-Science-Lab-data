# Kepler-993

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63365721 | 8 | 10 min, 3 min, 2 min | 66,878 | 2459391 to 2460559 |
| Kepler | kplr008367644 | 14 | 29 min, 59 s | 88,899 | 2455185 to 2456424 |

## Kepler-993 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.75) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | folded (SNR 48.8) | — | 0.05800 +0.00116 −0.00113 | 88.97 +0.06 −0.06 | 0.842 +0.016 −0.020 | 46.58 +1.95 −1.76 | 2.322 +0.053 −0.052 | 3364 +136 −129 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455807.48399 ± 0.00178, P 22.0855338 ± 0.00011 d, 2770 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-993 b folded, Kepler](figures/Kepler-993_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-993 b subtracted; 66,600 points over 1168.56 d, white noise 27300 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.05026 d | 40290 | 2.46 | 7.743 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 61.66881 d | 41530 | 2.46 | 7.737 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 89.15566 d | 41100 | 2.46 | 7.67 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 97.76291 d | 42840 | 2.08 | 7.512 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 91.3866 d | 32600 | 2.91 | 7.496 | 2 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-993 b subtracted; 88,580 points over 1238.55 d, white noise 677 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.46078 d | 645.1 | 1.21 | 6.57 | 12 | candidate |
| 72.98957 d | 762.5 | 1.79 | 6.551 | 13 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 3, 5.3σ; another planet's transit or a gap's edge?)) |
| 10.68747 d | 326.6 | 1.09 | 6.191 | 25 | alias |
| 16.24752 d | 344.5 | 1.4 | 6.163 | 58 | candidate |
| 10.07245 d | 288 | 1.39 | 6.14 | 79 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

