# TOI-1630

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 317597583 | 12 | 2 min, 30 min | 177,725 | 2458765 to 2460663 |

## TOI-1630.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 23 | 4.68 | 0.02771 +0.00063 −0.00059 | 88.25 +0.15 −0.15 | 0.813 +0.023 −0.026 | 26.63 +1.57 −1.44 | 2.170 +0.041 −0.034 | 768 +36 −32 | ok, 23 windows |

**All missions on one line:** 23 times over 5.1 yr; T0 2459629.830394 ± 0.000626, P 12.05571923 ± 1.1e-5 d; χ²ᵣ 0.6876, scatter 4.253 min (median error 4.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2166 ± 1490 ms/yr (ΔBIC 1.018).

![O − C of TOI-1630.01](figures/TOI-1630.01_oc.svg)

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 245 m/s, mass < 2.666 M Jup (95%), e held.

![TOI-1630.01 folded, TESS](figures/TOI-1630.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1630.01 subtracted; 176,976 points over 1898.1 d, white noise 685.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.98. Listed: 98.56166 d (1159 ppm, SNR 26.25, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.56166 d | 1159 | 12 | 26.25 | 2 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.4σ (920 and 1753 ppm): an eclipsing binary at 197.1233 d?) |
| 77.45545 d | 801 | 5.85 | 21.08 | 3 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 115.2; odd/even depths differ by 13.7σ; odd/even depths differ by 13.7σ (134 and 1206 ppm): an eclipsing binary at 154.9109 d?) |
| 51.63697 d | 712.9 | 6.93 | 20.73 | 3 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 142.2; odd/even depths differ by 12.7σ; odd/even depths differ by 12.8σ (1677 and 512 ppm): an eclipsing binary at 103.2739 d?) |
| 83.41397 d | 822.2 | 5.4 | 20.55 | 3 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 114.3; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (989 and 696 ppm): an eclipsing binary at 166.8279 d?) |
| 99.61782 d | 837 | 6.94 | 19.81 | 2 | alias (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
