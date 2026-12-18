# TOI-1431

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 375506058 | 10 | 2 min, 3 min | 165,566 | 2458711 to 2460610 |

## TOI-1431 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | 94 | 0.428 | — | — | — | — | — | — | no posterior, 94 windows |

TESS fit: The sampler stopped (time limit reached) with 2.4 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 94 times over 5.2 yr; T0 2459984.786101 ± 0.000033, P 2.65023121 ± 1.4e-7 d; χ²ᵣ 1.142, scatter 0.4806 min (median error 0.428 min). No flag.

No period stands out in the O − C.

Period change (not significant): -27.83 ± 15.5 ms/yr (ΔBIC 0.8609).

![O − C of TOI-1431 b](figures/TOI-1431_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1431 b subtracted; 164,814 points over 1898.94 d, white noise 360.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.650229 d | 95.16 | 2.13 | 13.45 | 91 | residue |
| 94.32077 d | 551.4 | 5.24 | 13.31 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 96.63505 d | 608.6 | 5.24 | 11.73 | 2 | candidate (single event: one transit carries 96% of the SNR²; odd/even depths differ by 5.6σ (181 and 617 ppm): an eclipsing binary at 193.2701 d?) |
| 1.325106 d | 53.04 | 2.02 | 10.5 | 185 | residue (inconsistent depths: χ²/dof 2.1; odd/even depths differ by 8.5σ; odd/even depths differ by 8.1σ (97 and 15 ppm): an eclipsing binary at 2.6502 d?) |
| 47.15745 d | 238.8 | 6.17 | 10.26 | 5 | candidate (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 16.4; odd/even depths differ by 7.1σ; odd/even depths differ by 7.4σ (79 and 409 ppm): an eclipsing binary at 94.3149 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

