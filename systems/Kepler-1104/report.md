# Kepler-1104

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27186509 | 12 | 30 min, 2 min, 3 min | 172,935 | 2458683 to 2460584 |
| Kepler | kplr011460462 | 28 | 29 min, 59 s | 772,668 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 8.544 d in 2 of 9 sectors (not reliable); 5-95 % range 4.558 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.62 mmag (an upper bound).

## Kepler-1104 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 21.3) | — | 0.00944 +0.00044 −0.00048 | 84.44 +0.26 −0.29 | 0.896 +0.012 −0.015 | 9.24 +0.34 −0.36 | 1.948 +0.086 −0.075 | 89 +9 −9 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455672.32916 ± 0.00164, P 5.0372885 ± 0.0000199 d, 72 ppm in the fold.

Kepler fit: 124 of 247 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 4503 m/s, mass < 46.42 M Jup (95%), e held.

![Kepler-1104 b folded, Kepler](figures/Kepler-1104_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1104 b subtracted; 172,181 points over 1900.97 d, white noise 3877 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.43. Listed: 95.37854 d (40120 ppm, SNR 26.08, 2 transits); 77.50132 d (25510 ppm, SNR 24.08, 2 transits); 58.47538 d (18110 ppm, SNR 23.27, 3 transits); 79.68177 d (14730 ppm, SNR 19.58, 3 transits); 94.54085 d (31620 ppm, SNR 18.12, 2 transits); 87.59813 d (31090 ppm, SNR 17.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.37854 d | 40120 | 2.62 | 26.08 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 92.90653 d | 39380 | 2.58 | 25.34 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?)) |
| 77.50132 d | 25510 | 0.53 | 24.08 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.4σ (14602 and 27107 ppm): an eclipsing binary at 155.0026 d?) |
| 58.47538 d | 18110 | 0.538 | 23.27 | 3 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 31, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.1σ (24702 and 10508 ppm): an eclipsing binary at 116.9508 d?) |
| 79.68177 d | 14730 | 0.488 | 19.58 | 3 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 9, -11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.8σ (13996 and 31645 ppm): an eclipsing binary at 159.3635 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1104 b subtracted; 769,688 points over 1437.39 d, white noise 79.25 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.56083 d | 39.29 | 4.42 | 5.927 | 37 | candidate |
| 1.439477 d | 7.937 | 4.55 | 5.845 | 862 | alias |
| 4.468092 d | 12.46 | 6.07 | 5.681 | 273 | alias |
| 1.080307 d | 6.811 | 4.15 | 5.595 | 1142 | alias |
| 2.878851 d | 11.63 | 3.63 | 5.595 | 428 | variability |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1104 b subtracted; 941,869 points over 5630.8 d, white noise 349.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.14759 d | 103.5 | 1.75 | 6.899 | 15 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 8.3σ; another planet's transit or a gap's edge?)) |
| 46.07854 d | 71.59 | 1.02 | 5.635 | 18 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 21, 9.8σ; another planet's transit or a gap's edge?)) |
| 29.55454 d | 50.08 | 1.38 | 5.44 | 43 | alias |
| 56.72337 d | 52.4 | 1.89 | 4.634 | 26 | alias |
| 35.86545 d | 35.81 | 2.1 | 4.531 | 47 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

