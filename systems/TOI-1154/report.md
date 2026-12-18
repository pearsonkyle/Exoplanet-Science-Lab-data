# TOI-1154

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 459970307 | 41 | 2 min | 659,056 | 2458683 to 2460663 |

## TOI-1154 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | 37 | 8.81 | 0.02722 +0.00043 −0.00043 | 89.65 +0.24 −0.28 | 0.216 +0.153 −0.148 | 35.55 +0.78 −1.61 | 4.686 +0.043 −0.043 | 741 +24 −23 | ok, 37 windows |

**All missions on one line:** 37 times over 5.4 yr; T0 2459708.709534 ± 0.002150, P 21.74560471 ± 7.4e-5 d; χ²ᵣ 5.371, scatter 34.9 min (median error 8.81 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2560 ± 8720 ms/yr (ΔBIC 3.148).

![O − C of TOI-1154 b](figures/TOI-1154_b_oc.svg)

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 393.5 m/s, mass < 5.497 M Jup (95%), e held.

![TOI-1154 b folded, TESS](figures/TOI-1154_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1154 b subtracted; 656,080 points over 1979.43 d, white noise 736.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.5712 d | 727.1 | 2.96 | 11.05 | 11 | candidate (inconsistent depths: χ²/dof 17.1) |
| 90.54065 d | 640.4 | 2.61 | 9.903 | 12 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 15.5; odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (309 and 874 ppm): an eclipsing binary at 181.0813 d?) |
| 77.74963 d | 554.3 | 2.11 | 8.29 | 12 | candidate (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 13.2; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (793 and 284 ppm): an eclipsing binary at 155.4993 d?) |
| 45.27023 d | 403.5 | 1.92 | 7.232 | 20 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 13.5; odd/even depths differ by 7.8σ; odd/even depths differ by 7.1σ (-107 and 727 ppm): an eclipsing binary at 90.5405 d?) |
| 45.85588 d | 339.5 | 2.58 | 6.608 | 20 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 6.1) |

![Periodogram, TESS](figures/residual_tess.svg)

