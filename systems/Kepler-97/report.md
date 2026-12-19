# Kepler-97

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399951991 | 12 | 30 min, 2 min | 159,074 | 2458683 to 2460559 |
| Kepler | kplr011075737 | 28 | 29 min, 59 s | 974,949 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 4.005 ppt. ZTF g: 5.922 d in 1 of 17 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-97 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 111 | not recovered (fold SNR 1.77) | — | — | — | — | — | — | — | not run |
| Kepler | 342 | folded (SNR 59.9) | — | 0.01350 +0.00039 −0.00033 | 87.21 +1.63 −1.48 | 0.397 +0.160 −0.220 | 8.18 +0.56 −0.72 | 2.257 +0.033 −0.034 | 182 +11 −9 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 368 transits folded at one period: T0 2455687.71541 ± 0.00205, P 2.5866352 ± 0.0000125 d, 183 ppm in the fold.

Kepler fit: 114 of 341 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 4474 m/s, mass < 30.96 M Jup (95%), e held. The catalogue: K 1.65 m/s, 0.011 M Jup, e 0.

![Kepler-97 b folded, Kepler](figures/Kepler-97_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-97 b subtracted; 158,305 points over 1875.84 d, white noise 3746 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.69521 d | 8642 | 3.96 | 32.18 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 107.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 111.7σ; odd/even depths differ by 114.1σ (118185 and 264 ppm): an eclipsing binary at 77.3904 d?) |
| 12.93474 d | 1940 | 5.03 | 23.24 | 26 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 930.9; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (2307 and 1615 ppm): an eclipsing binary at 25.8695 d?; secondary eclipse at phase 0.078, 67% of the transit's depth (SNR 16.6): a companion that bright is a star (eclipsing binary)) |
| 33.43824 d | 3629 | 4.45 | 22.59 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 116.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.0σ (558 and 7667 ppm): an eclipsing binary at 66.8765 d?) |
| 34.47973 d | 4213 | 3.81 | 22.44 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 31, 113.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.9σ; odd/even depths differ by 44.9σ (21137 and 175 ppm): an eclipsing binary at 68.9595 d?) |
| 35.83784 d | 3443 | 4.35 | 22.24 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 116.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.1σ; odd/even depths differ by 20.1σ (6711 and 478 ppm): an eclipsing binary at 71.6757 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-97 b subtracted; 971,843 points over 1470.43 d, white noise 486.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.55713 d | 195.8 | 0.886 | 6.563 | 7 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 6.6σ (38 and 429 ppm): an eclipsing binary at 155.1143 d?) |
| 37.29118 d | 131.7 | 0.632 | 5.933 | 15 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 39, 18.4σ; another planet's transit or a gap's edge?)) |
| 93.10085 d | 52.47 | 8.23 | 5.887 | 8 | residue |
| 38.80058 d | 76.84 | 1.67 | 5.576 | 21 | residue |
| 99.79607 d | 116.1 | 1.94 | 5.558 | 8 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-97 b subtracted; 1,130,504 points over 5605.67 d, white noise 507.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.97955 d | 82.31 | 3.82 | 6.232 | 11 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 847.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (43 and 166 ppm): an eclipsing binary at 189.9591 d?) |
| 34.48055 d | 52.28 | 2.14 | 5.094 | 37 | alias |
| 46.40978 d | 77.86 | 1.51 | 5.049 | 24 | alias (one transit deviates (epoch 103, -15.9σ; another planet's transit or a gap's edge?)) |
| 47.40836 d | 53.38 | 2.8 | 4.846 | 23 | alias |
| 25.18088 d | 54.57 | 1.33 | 4.628 | 40 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

