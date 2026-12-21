# Kepler-482

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27987264 | 8 | 30 min, 2 min, 3 min | 103,331 | 2458683 to 2460367 |
| Kepler | kplr010810838 | 29 | 29 min, 59 s | 1,004,846 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 7.264 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-482 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 17 | 4.33 | 0.03308 +0.00057 −0.00051 | 89.40 +0.03 −0.04 | 0.826 +0.015 −0.017 | 78.17 +2.84 −2.87 | 3.421 +0.056 −0.048 | 1094 +38 −33 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.9 yr; T0 2455766.795287 ± 0.000896, P 56.35414664 ± 1.3e-4 d; χ²ᵣ 1.736, scatter 5.445 min (median error 4.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 20420 ± 22200 ms/yr (ΔBIC 1.363).

![O − C of Kepler-482 b](figures/Kepler-482_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 6925 m/s, mass < 121.8 M Jup (95%), e held.

![Kepler-482 b folded, Kepler](figures/Kepler-482_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-482 b subtracted; 102,883 points over 1684.08 d, white noise 6850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.23. Listed: 98.70542 d (20620 ppm, SNR 11.82, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.70542 d | 20620 | 4.05 | 11.82 | 2 | candidate (single event: one transit carries 80% of the SNR²; odd/even depths differ by 5.8σ (7288 and 21241 ppm): an eclipsing binary at 197.4108 d?) |
| 83.51908 d | 20660 | 3.72 | 11.76 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 63.86778 d | 20520 | 3.75 | 11.73 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 97.05232 d | 8528 | 3.42 | 9.012 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.4σ (5086 and 23034 ppm): an eclipsing binary at 194.1046 d?) |
| 88.96463 d | 8528 | 3.42 | 9.012 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-482 b subtracted; 1,001,802 points over 1459.46 d, white noise 859.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.8819 d | 328.2 | 0.781 | 7.681 | 9 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, 19.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.2σ (152 and 610 ppm): an eclipsing binary at 173.7638 d?) |
| 92.35523 d | 499.8 | 0.36 | 7.62 | 8 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.4σ (911 and 124 ppm): an eclipsing binary at 184.7105 d?) |
| 52.00493 d | 377.7 | 0.361 | 6.779 | 13 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 28, 20.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (175 and 606 ppm): an eclipsing binary at 104.0099 d?) |
| 52.54885 d | 231.3 | 0.871 | 6.767 | 13 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 27, 18.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.8σ (373 and 110 ppm): an eclipsing binary at 105.0977 d?) |
| 43.60149 d | 263.9 | 0.486 | 6.421 | 17 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 33, 20.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.0σ (420 and 94 ppm): an eclipsing binary at 87.2030 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-482 b subtracted; 1,105,116 points over 5402.93 d, white noise 876.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.25349 d | 169.1 | 2.59 | 6.515 | 11 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, 8.0σ; another planet's transit or a gap's edge?)) |
| 51.4493 d | 230.6 | 0.656 | 6.444 | 16 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 28, 21.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ) |
| 61.84763 d | 232.6 | 0.823 | 6.375 | 14 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, 20.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (360 and 116 ppm): an eclipsing binary at 123.6953 d?) |
| 92.35333 d | 251.9 | 0.892 | 6.022 | 9 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 19.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.3σ (535 and 71 ppm): an eclipsing binary at 184.7067 d?) |
| 52.37899 d | 214.6 | 0.727 | 5.824 | 17 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 27, 13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

