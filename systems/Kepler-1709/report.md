# Kepler-1709

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164464070 | 9 | 30 min, 2 min | 120,400 | 2458683 to 2460533 |
| Kepler | kplr007941200 | 41 | 29 min, 59 s | 1,519,478 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.229 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 42.96 mmag (an upper bound).

## Kepler-1709 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.04) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | 19 | 2.17 | 0.02812 +0.00041 −0.00048 | 89.25 +0.02 −0.03 | 0.902 +0.006 −0.006 | 69.15 +1.86 −1.93 | 3.581 +0.039 −0.035 | 791 +23 −27 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 19 times over 3.8 yr; T0 2455758.897526 ± 0.000378, P 65.70460107 ± 6.6e-5 d; χ²ᵣ 1.347, scatter 2.6 min (median error 2.17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8305 ± 12200 ms/yr (ΔBIC 2.319).

![O − C of Kepler-1709 b](figures/Kepler-1709_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 690.2 m/s, mass < 13.81 M Jup (95%), e held.

![Kepler-1709 b folded, Kepler](figures/Kepler-1709_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1709 b subtracted; 119,851 points over 1849.75 d, white noise 2106 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.13104 d | 2216 | 1.85 | 9.006 | 2 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 19, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (3391 and 1376 ppm): an eclipsing binary at 164.2621 d?) |
| 94.47939 d | 2700 | 1.56 | 8.937 | 2 | candidate (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (3576 and 1560 ppm): an eclipsing binary at 188.9588 d?) |
| 75.64606 d | 2569 | 1.56 | 8.843 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 4, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (3576 and 1471 ppm): an eclipsing binary at 151.2921 d?) |
| 87.80227 d | 2206 | 1.69 | 8.369 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 18, 3.2σ; another planet's transit or a gap's edge?)) |
| 78.23952 d | 2365 | 1.42 | 8.323 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 20, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (1171 and 3614 ppm): an eclipsing binary at 156.4790 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1709 b subtracted; 1,514,773 points over 1470.42 d, white noise 276 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.70068 d | 74.27 | 2.83 | 7.483 | 12 | threshold (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 10, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (36 and 118 ppm): an eclipsing binary at 199.4014 d?) |
| 92.85612 d | 41.47 | 6.21 | 7.115 | 15 | threshold (one transit deviates (epoch 11, 4.3σ; another planet's transit or a gap's edge?)) |
| 32.48817 d | 22.86 | 6.04 | 6.359 | 39 | candidate (one transit deviates (epoch 32, 3.5σ; another planet's transit or a gap's edge?)) |
| 49.55737 d | 46.22 | 2.32 | 6.192 | 26 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 21, 7.5σ; another planet's transit or a gap's edge?)) |
| 2.633713 d | 13.75 | 1.31 | 6.184 | 448 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1709 b subtracted; 1,635,282 points over 5579.6 d, white noise 281.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.70099 d | 72.85 | 2.92 | 7.864 | 14 | alias (one transit deviates (epoch 10, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (35 and 116 ppm): an eclipsing binary at 199.4020 d?) |
| 92.85527 d | 41.54 | 6.21 | 7.457 | 18 | candidate (one transit deviates (epoch 11, 4.4σ; another planet's transit or a gap's edge?)) |
| 57.33411 d | 51.09 | 1.98 | 6.255 | 24 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 17, 7.4σ; another planet's transit or a gap's edge?)) |
| 33.36191 d | 31.22 | 3.04 | 6.198 | 45 | candidate (one transit deviates (epoch 31, 7.4σ; another planet's transit or a gap's edge?)) |
| 56.11662 d | 44.77 | 2.75 | 6.014 | 24 | candidate (inconsistent depths: χ²/dof 5.9) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

