# TOI-2180

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298663873 | 41 | 2 min, 30 min | 624,349 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 41 sectors; 5-95 % range 0.5446 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2180 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.86 | 0.06293 +0.00045 −0.00034 | 89.90 +0.05 −0.05 | 0.216 +0.094 −0.117 | 106.97 +1.95 −2.71 | 24.143 +0.083 −0.074 | 3960 +57 −43 | ok, 3 windows |

**All missions on one line:** 3 times over 2.8 yr; T0 2459351.111950 ± 0.020200, P 260.17162758 ± 1.1e-2 d; χ²ᵣ 591, scatter 43.92 min (median error 1.86 min). No flag.

![O − C of TOI-2180 b](figures/TOI-2180_b_oc.svg)

**Velocities:** no velocities.

![TOI-2180 b folded, TESS](figures/TOI-2180_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2180 b subtracted; 621,333 points over 1979.43 d, white noise 503.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.12375 d | 664.7 | 3 | 29.98 | 10 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 499.8; odd/even depths differ by 14.5σ; odd/even depths differ by 14.5σ (282 and 934 ppm): an eclipsing binary at 186.2475 d?) |
| 97.76563 d | 880.2 | 2.6 | 29.44 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 60.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.3σ; odd/even depths differ by 40.2σ (2620 and 53 ppm): an eclipsing binary at 195.5313 d?) |
| 96.73474 d | 800.9 | 2.72 | 28.9 | 7 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 61.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.4σ; odd/even depths differ by 23.0σ (72 and 1362 ppm): an eclipsing binary at 193.4695 d?) |
| 87.03956 d | 728.8 | 2.7 | 27.31 | 8 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 62.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.1σ; odd/even depths differ by 23.4σ (89 and 1342 ppm): an eclipsing binary at 174.0791 d?) |
| 89.31919 d | 629.2 | 2.68 | 26.05 | 10 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 63.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.4σ; odd/even depths differ by 23.4σ (1256 and 119 ppm): an eclipsing binary at 178.6384 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

