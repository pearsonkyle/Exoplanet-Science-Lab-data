# Kepler-1999

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48131702 | 4 | 2 min | 62,857 | 2460340 to 2460559 |
| Kepler | kplr010843431 | 4 | 29 min | 13,453 | 2456107 to 2456424 |

## Kepler-1999 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 12) | — | 0.03182 +0.00174 −0.00165 | 89.03 +0.53 −0.42 | 0.398 +0.147 −0.216 | 23.38 +1.23 −1.27 | 2.693 +0.144 −0.128 | 1013 +114 −102 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2456263.05240 ± 0.0022, P 8.7391898 ± 0.000211 d, 1020 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1999 b folded, Kepler](figures/Kepler-1999_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1999 b subtracted; 62,488 points over 219.425 d, white noise 58090 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.46041 d | 51860 | 4.36 | 9.837 | 2 | alias (single event: one transit carries 95% of the SNR²; odd/even depths differ by 4.5σ (7165 and 51916 ppm): an eclipsing binary at 54.9208 d?) |
| 33.56622 d | 54980 | 4.29 | 9.733 | 1 |  (1 transit with data) |
| 53.9404 d | 42210 | 4.34 | 9.412 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (54756 and 20255 ppm): an eclipsing binary at 107.8808 d?) |
| 42.27378 d | 34810 | 4.01 | 9.063 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 3, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (56498 and 18609 ppm): an eclipsing binary at 84.5476 d?) |
| 39.69123 d | 42270 | 3.74 | 8.939 | 3 | alias (single event: one transit carries 92% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1999 b subtracted; 13,419 points over 316.801 d, white noise 981.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.39899 d | 1302 | 3.27 | 6.899 | 5 | candidate |
| 53.43514 d | 1742 | 1.36 | 6.233 | 5 | alias |
| 5.384404 d | 901.6 | 0.495 | 5.914 | 0 |  (0 transits with data) |
| 1.771328 d | 593.5 | 0.315 | 5.392 | 0 |  (0 transits with data) |
| 2.045662 d | 615.4 | 0.353 | 5.316 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

