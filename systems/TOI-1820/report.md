# TOI-1820

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 393831507 | 2 | 30 min, 2 min | 14,556 | 2458900 to 2459664 |

## TOI-1820 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 1.68 | 0.07966 +0.00118 −0.00119 | 83.73 +0.34 −0.26 | 0.860 +0.011 −0.015 | 7.95 +0.30 −0.23 | 3.045 +0.052 −0.044 | 6346 +189 −188 | ok, 7 windows |

**All missions on one line:** 7 times over 2.1 yr; T0 2459389.131005 ± 0.000452, P 4.86067399 ± 6.2e-6 d; χ²ᵣ 0.37, scatter 0.8667 min (median error 1.68 min). No flag.

![O − C of TOI-1820 b](figures/TOI-1820_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 650.2 m/s, mass < 5.649 M Jup (95%), e held. The catalogue: K 273 m/s, 2.3 M Jup, e 0.043.

![TOI-1820 b folded, TESS](figures/TOI-1820_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1820 b subtracted; 14,498 points over 764.179 d, white noise 830.7 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.286419 d | 534 | 2.06 | 6.157 | 5 | residue (single event: one transit carries 51% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (857 and 310 ppm): an eclipsing binary at 14.5728 d?) |
| 3.003742 d | 362.3 | 1.3 | 5.667 | 12 | unstable |
| 1.644942 d | 476.5 | 0.395 | 5.638 | 11 | candidate |
| 8.129551 d | 548.7 | 1.97 | 5.614 | 4 | candidate |
| 2.428782 d | 259.5 | 2.16 | 5.531 | 16 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

