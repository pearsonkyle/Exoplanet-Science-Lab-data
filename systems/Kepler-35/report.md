# Kepler-35

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271040768 | 10 | 2 min | 177,850 | 2458683 to 2460559 |
| Kepler | kplr009837578 | 25 | 29 min, 59 s | 577,869 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 68.45 ppt. ZTF g: 2.765 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | not recovered (fold SNR 1.42) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.42; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-35 b subtracted; 177,208 points over 1875.85 d, white noise 52550 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 31.4. Listed: 10.36687 d (209400 ppm, SNR 199.2, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.36687 d | 209400 | 5.91 | 199.2 | 25 | threshold (inconsistent depths: χ²/dof 85.7; odd/even depths differ by 42.1σ; odd/even depths differ by 39.7σ (293284 and 209610 ppm): an eclipsing binary at 20.7337 d?; odd/even transits offset by -156.6 min (135.5σ): an eccentric eclipsing binary at 20.7337 d?) |
| 20.73369 d | 371800 | 4.2 | 190.5 | 11 | alias (inconsistent depths: χ²/dof 10.5; secondary eclipse at phase 0.505, 67% of the transit's depth (SNR 141.9): a companion that bright is a star (eclipsing binary)) |
| 41.46721 d | 379000 | 4.05 | 154.3 | 7 | alias (one transit deviates (epoch 0, -6.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.753, 68% of the transit's depth (SNR 109.8): a companion that bright is a star (eclipsing binary)) |
| 5.183372 d | 102800 | 5.72 | 137.8 | 50 | alias (inconsistent depths: χ²/dof 444.5; odd/even depths differ by 142.2σ; odd/even depths differ by 141.5σ (841 and 212353 ppm): an eclipsing binary at 10.3667 d?) |
| 31.10042 d | 203900 | 6.15 | 129.5 | 10 | alias (inconsistent depths: χ²/dof 43.0; odd/even depths differ by 17.4σ; odd/even depths differ by 26.3σ (287760 and 204050 ppm): an eclipsing binary at 62.2008 d?; odd/even transits offset by -157.5 min (77.9σ): an eccentric eclipsing binary at 62.2008 d?; secondary eclipse at phase 0.334, 96% of the transit's depth (SNR 110.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-35 b subtracted; 576,006 points over 1459.46 d, white noise 549.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 159. Listed: 10.36646 d (158700 ppm, SNR 9176, 124 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.36646 d | 158700 | 6.52 | 9176 | 124 | threshold (inconsistent depths: χ²/dof 157433.4; odd/even depths differ by 2316.0σ; odd/even depths differ by 897.8σ (195974 and 161536 ppm): an eclipsing binary at 20.7329 d?) |
| 20.73364 d | 211900 | 5.8 | 8935 | 62 | alias (inconsistent depths: χ²/dof 3302.2; odd/even depths differ by 60.2σ; odd/even depths differ by 59.8σ (213223 and 210385 ppm): an eclipsing binary at 41.4673 d?; secondary eclipse at phase 0.495, 83% of the transit's depth (SNR 5179.9): a companion that bright is a star (eclipsing binary)) |
| 41.46704 d | 214700 | 5.72 | 6493 | 33 | alias (inconsistent depths: χ²/dof 2293.8; odd/even depths differ by 57.6σ; odd/even depths differ by 53.2σ (212953 and 216478 ppm): an eclipsing binary at 82.9341 d?; secondary eclipse at phase 0.501, 96% of the transit's depth (SNR 5926.5): a companion that bright is a star (eclipsing binary)) |
| 5.183179 d | 75030 | 5.72 | 5936 | 249 | alias (inconsistent depths: χ²/dof 252473.5; odd/even depths differ by 6663.6σ; odd/even depths differ by 6688.0σ (-24 and 170704 ppm): an eclipsing binary at 10.3664 d?) |
| 31.09998 d | 165400 | 6.65 | 5632 | 43 | alias (inconsistent depths: χ²/dof 131122.0; odd/even depths differ by 618.1σ; odd/even depths differ by 254.7σ (197062 and 181576 ppm): an eclipsing binary at 62.2000 d?; secondary eclipse at phase 0.334, 94% of the transit's depth (SNR 5202.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-35 b subtracted; 753,214 points over 5594.69 d, white noise 1560 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 160. Listed: 10.36655 d (160700 ppm, SNR 8905, 150 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.36655 d | 160700 | 6.52 | 8905 | 150 | threshold (inconsistent depths: χ²/dof 110178.3; odd/even depths differ by 1815.9σ; odd/even depths differ by 835.1σ (196775 and 163578 ppm): an eclipsing binary at 20.7331 d?) |
| 20.73379 d | 221000 | 5.34 | 8514 | 76 | alias (inconsistent depths: χ²/dof 2081.6; odd/even depths differ by 53.1σ; odd/even depths differ by 50.8σ (222280 and 219638 ppm): an eclipsing binary at 41.4676 d?; secondary eclipse at phase 0.495, 82% of the transit's depth (SNR 4977.0): a companion that bright is a star (eclipsing binary)) |
| 41.46745 d | 214800 | 5.72 | 6286 | 41 | alias (inconsistent depths: χ²/dof 1893.2; odd/even depths differ by 73.1σ; odd/even depths differ by 61.3σ (213076 and 217282 ppm): an eclipsing binary at 82.9349 d?; secondary eclipse at phase 0.501, 95% of the transit's depth (SNR 5698.3): a companion that bright is a star (eclipsing binary)) |
| 5.183178 d | 74830 | 5.72 | 5737 | 299 | alias (inconsistent depths: χ²/dof 196690.5; odd/even depths differ by 6407.7σ; odd/even depths differ by 6466.6σ (-23 and 170638 ppm): an eclipsing binary at 10.3664 d?) |
| 31.09959 d | 164700 | 6.64 | 5444 | 52 | alias (inconsistent depths: χ²/dof 108046.9; odd/even depths differ by 564.7σ; odd/even depths differ by 239.4σ (195374 and 180351 ppm): an eclipsing binary at 62.1992 d?; secondary eclipse at phase 0.333, 94% of the transit's depth (SNR 4954.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
