# Kepler-540

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159452015 | 9 | 30 min, 2 min | 123,618 | 2458683 to 2460533 |
| Kepler | kplr008686097 | 38 | 29 min, 59 s | 1,290,273 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.544 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-540 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.4) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 7 | 3.43 | 0.02366 +0.00027 −0.00023 | 89.83 +0.08 −0.06 | 0.330 +0.094 −0.142 | 112.91 +4.57 −4.49 | 11.320 +0.049 −0.047 | 560 +13 −11 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.3 yr; T0 2455760.745177 ± 0.003830, P 172.70077616 ± 1.7e-3 d; χ²ᵣ 18.75, scatter 14.12 min (median error 3.43 min). Flags: excess scatter.

![O − C of Kepler-540 b](figures/Kepler-540_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1549 m/s, mass < 45.62 M Jup (95%), e held.

![Kepler-540 b folded, Kepler](figures/Kepler-540_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-540 b subtracted; 123,001 points over 1849.75 d, white noise 2787 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.28286 d | 2319 | 1.91 | 7.117 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 83.70864 d | 1828 | 1.34 | 6.817 | 4 | candidate |
| 65.35963 d | 2138 | 2.25 | 6.618 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 79.04463 d | 1583 | 3.74 | 6.565 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 92.99368 d | 1581 | 3.74 | 6.556 | 2 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-540 b subtracted; 1,285,604 points over 1470.43 d, white noise 366.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.69056 d | 123.8 | 1.23 | 7.947 | 12 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 40.3; odd/even depths differ by 4.6σ; odd/even depths differ by 5.2σ (43 and 206 ppm): an eclipsing binary at 197.3811 d?) |
| 85.39074 d | 115.4 | 1.15 | 7.862 | 13 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 17, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ (174 and 66 ppm): an eclipsing binary at 170.7815 d?) |
| 61.83708 d | 114.9 | 0.944 | 7.844 | 15 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, 23.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.0σ (181 and 62 ppm): an eclipsing binary at 123.6742 d?) |
| 95.56406 d | 139.5 | 0.927 | 7.672 | 10 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 23.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.8σ (225 and 50 ppm): an eclipsing binary at 191.1281 d?) |
| 78.76901 d | 96.09 | 1.59 | 7.232 | 14 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-540 b subtracted; 1,409,293 points over 5579.6 d, white noise 373.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.83712 d | 109.2 | 0.974 | 7.76 | 17 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 23, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 3.8σ (168 and 60 ppm): an eclipsing binary at 123.6742 d?) |
| 98.69008 d | 110.2 | 1.34 | 7.532 | 13 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 32.1; odd/even depths differ by 4.0σ; odd/even depths differ by 4.5σ (42 and 174 ppm): an eclipsing binary at 197.3802 d?) |
| 72.72009 d | 48.9 | 3.79 | 7.22 | 21 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 20, 11.0σ; another planet's transit or a gap's edge?)) |
| 57.65296 d | 55.44 | 2.87 | 7.031 | 23 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 13.7σ; another planet's transit or a gap's edge?)) |
| 45.18165 d | 125.4 | 0.423 | 6.931 | 24 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 32, 25.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.7σ (52 and 186 ppm): an eclipsing binary at 90.3633 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

