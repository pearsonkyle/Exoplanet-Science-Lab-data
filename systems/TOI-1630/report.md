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

**TESS:** TOI-1630.01 subtracted; 176,953 points over 1898.1 d, white noise 685.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.99. Listed: 98.5644 d (1219 ppm, SNR 26.37, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.5644 d | 1219 | 10.5 | 26.37 | 2 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 8.3σ (920 and 1728 ppm): an eclipsing binary at 197.1288 d?; odd/even transits offset by 51.8 min (4.7σ): an eccentric eclipsing binary at 197.1288 d?) |
| 77.45639 d | 793.1 | 5.81 | 20.95 | 3 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 119.5; odd/even depths differ by 13.8σ; odd/even depths differ by 13.6σ (134 and 1199 ppm): an eclipsing binary at 154.9128 d?) |
| 51.63753 d | 711.2 | 6.93 | 20.8 | 3 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 144.0; odd/even depths differ by 12.7σ; odd/even depths differ by 12.8σ (1677 and 517 ppm): an eclipsing binary at 103.2751 d?) |
| 83.41488 d | 822 | 5.4 | 20.6 | 3 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 114.0; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (995 and 697 ppm): an eclipsing binary at 166.8298 d?) |
| 99.61769 d | 817.2 | 7.54 | 20.02 | 2 | alias (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (912 and 649 ppm): an eclipsing binary at 199.2354 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

