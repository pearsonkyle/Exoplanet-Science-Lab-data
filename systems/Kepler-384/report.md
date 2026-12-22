# Kepler-384

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158114249 | 9 | 30 min, 10 min, 2 min | 86,092 | 2458683 to 2460559 |
| Kepler | kplr008611832 | 25 | 29 min, 59 s | 641,607 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.678 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.577 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.868 mmag (an upper bound).

## Kepler-384 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 14.4) | — | 0.01042 +0.00038 −0.00037 | 87.81 +0.17 −0.17 | 0.744 +0.032 −0.031 | 19.49 +0.79 −0.69 | 6.055 +0.182 −0.206 | 109 +8 −8 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455673.91471 ± 0.00483, P 22.5960624 ± 0.000265 d, 90 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.278 +0.035 −0.030 g/cm³, every a/R★ from it): Rp/R★ 0.01114 +0.00105 −0.00112, i 87.61 +0.31 −0.20°, b 0.827 +0.042 −0.113, a/R★ 19.57 +0.79 −0.73.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 3798 m/s, mass < 50.09 M Jup (95%), e held.

![Kepler-384 b folded, Kepler](figures/Kepler-384_b_kepler_fold.svg)

## Kepler-384 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 12.1) | — | 0.01318 +0.00071 −0.00063 | 88.31 +0.08 −0.08 | 0.913 +0.010 −0.012 | 31.00 +1.15 −1.12 | 4.898 +0.193 −0.167 | 174 +19 −16 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455655.47669 ± 0.00404, P 45.3486581 ± 0.000445 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.278 +0.035 −0.030 g/cm³, every a/R★ from it): Rp/R★ 0.01380 +0.00093 −0.00088, i 88.31 +0.08 −0.08°, b 0.918 +0.012 −0.013, a/R★ 31.14 +1.26 −1.17.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 5824 m/s, mass < 100.2 M Jup (95%), e held.

![Kepler-384 c folded, Kepler](figures/Kepler-384_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-384 b, Kepler-384 c subtracted; 85,699 points over 1875.84 d, white noise 5951 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.54298 d | 9102 | 1.55 | 7.662 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 11, -3.1σ; another planet's transit or a gap's edge?)) |
| 94.31404 d | 9951 | 1.43 | 7.657 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 95.34457 d | 10860 | 1.43 | 7.553 | 1 |  (1 transit with data) |
| 75.48345 d | 10030 | 1.43 | 7.342 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 89.32936 d | 10330 | 1.43 | 7.299 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-384 b, Kepler-384 c subtracted; 639,487 points over 1426.42 d, white noise 148.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Listed: 99.77869 d (211.7 ppm, SNR 8.955, 11 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77869 d | 211.7 | 2.11 | 8.955 | 11 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 29.7) |
| 97.70787 d | 207.8 | 2.09 | 8.335 | 10 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 10, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (80 and 310 ppm): an eclipsing binary at 195.4157 d?) |
| 89.21254 d | 157.6 | 2.61 | 8.101 | 13 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (229 and 76 ppm): an eclipsing binary at 178.4251 d?) |
| 56.62088 d | 139.2 | 2.24 | 7.955 | 20 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 18, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (61 and 220 ppm): an eclipsing binary at 113.2418 d?) |
| 67.31372 d | 128.6 | 2.47 | 7.87 | 19 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 15, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.5σ (215 and 66 ppm): an eclipsing binary at 134.6274 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-384 b, Kepler-384 c subtracted; 725,475 points over 5594.69 d, white noise 693.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77914 d | 211 | 2.11 | 8.711 | 14 | candidate (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 22.2) |
| 64.78408 d | 132.3 | 2.43 | 7.514 | 21 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 16, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (60 and 213 ppm): an eclipsing binary at 129.5682 d?) |
| 97.7083 d | 202.9 | 1.92 | 7.507 | 12 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 10, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (86 and 301 ppm): an eclipsing binary at 195.4166 d?) |
| 85.09592 d | 145.3 | 2.17 | 7.132 | 18 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 12, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (59 and 216 ppm): an eclipsing binary at 170.1918 d?) |
| 87.85533 d | 161.6 | 2.02 | 7.108 | 15 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (253 and 82 ppm): an eclipsing binary at 175.7107 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

