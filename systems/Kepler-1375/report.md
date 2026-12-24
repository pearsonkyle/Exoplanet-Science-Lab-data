# Kepler-1375

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272269239 | 9 | 30 min, 10 min, 2 min | 88,046 | 2458683 to 2460559 |
| Kepler | kplr007767162 | 14 | 29 min | 54,076 | 2455003 to 2456424 |

## Kepler-1375 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 72 | not recovered (fold SNR 28.2) | — | — | — | — | — | — | — | not run |
| Kepler | 343 | folded (SNR 12.4) | — | 0.00906 +0.00045 −0.00038 | 85.69 +2.57 −2.01 | 0.386 +0.154 −0.221 | 5.12 +0.27 −0.29 | 4.585 +0.245 −0.213 | 82 +8 −7 | ok, 342 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 28.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 370 transits folded at one period: T0 2455712.45563 ± 0.00371, P 3.3004192 ± 0.0000298 d, 79.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 16630 m/s, mass < 165.8 M Jup (95%), e held.

![Kepler-1375 b folded, Kepler](figures/Kepler-1375_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1375 b subtracted; 86,833 points over 1875.84 d, white noise 11550 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.6. Listed: 81.5301 d (213800 ppm, SNR 72.95, 3 transits); 1.656147 d (10470 ppm, SNR 40.51, 140 transits); 1.490545 d (8885 ppm, SNR 35.8, 156 transits); 1.324922 d (8146 ppm, SNR 34.7, 178 transits); 0.8280806 d (31430 ppm, SNR 30.54, 258 transits); 0.9936924 d (32090 ppm, SNR 28.08, 214 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.50637 d | 217100 | 4.95 | 73.65 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 1509.6) |
| 81.5301 d | 213800 | 4.94 | 72.95 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1559.8; odd/even depths differ by 48.6σ; odd/even depths differ by 48.5σ (31083 and 324997 ppm): an eclipsing binary at 163.0602 d?) |
| 80.19676 d | 186500 | 4.94 | 69.17 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 20, 43.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.3σ; odd/even depths differ by 47.2σ (34996 and 293922 ppm): an eclipsing binary at 160.3935 d?) |
| 83.56072 d | 172000 | 4.94 | 65.82 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, 47.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.5σ; odd/even depths differ by 16.1σ (182834 and 6039 ppm): an eclipsing binary at 167.1214 d?) |
| 50.13643 d | 165400 | 4.94 | 64.61 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 49.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1375 b subtracted; 53,897 points over 1421.19 d, white noise 151.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.75014 d | 62.84 | 7.92 | 5.113 | 69 | candidate |
| 14.98774 d | 41.42 | 15 | 4.842 | 76 | candidate |
| 70.05353 d | 149.6 | 3.18 | 4.62 | 17 | candidate |
| 36.11785 d | 53.81 | 17 | 4.137 | 29 | candidate |
| 34.79146 d | 71.89 | 8.43 | 4.094 | 32 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
