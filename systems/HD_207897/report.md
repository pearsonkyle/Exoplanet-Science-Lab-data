# HD 207897

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264678534 | 16 | 2 min | 255,705 | 2458791 to 2460663 |

## HD 207897 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 2.12 | 0.02907 +0.00025 −0.00026 | 88.75 +0.10 −0.10 | 0.693 +0.028 −0.029 | 31.85 +1.15 −1.14 | 2.954 +0.018 −0.018 | 845 +15 −15 | ok, 22 windows |

**All missions on one line:** 22 times over 5.1 yr; T0 2459703.788629 ± 0.000662, P 16.20166225 ± 1.6e-5 d; χ²ᵣ 4.458, scatter 4.409 min (median error 2.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 924.87 d, half-amplitude 6.468 ± 0.827 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000663.

![O − C of HD 207897 b](figures/HD_207897_b_oc.svg)

![HD 207897 b folded, TESS](figures/HD_207897_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 207897 b subtracted; 254,461 points over 1872.13 d, white noise 332.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.88476 d | 184.3 | 3.57 | 6.793 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 95.62174 d | 139.3 | 2.77 | 6.547 | 5 | candidate |
| 74.85861 d | 105.8 | 4.21 | 6.508 | 5 | candidate |
| 83.66696 d | 179.4 | 2.33 | 6.494 | 3 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (239 and 59 ppm): an eclipsing binary at 167.3339 d?) |
| 69.95867 d | 232 | 1.3 | 6.252 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

