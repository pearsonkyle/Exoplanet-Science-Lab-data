# HAT-P-23

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 305243225 | 3 | 2 min | 50,456 | 2459770 to 2460533 |

## HAT-P-23 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | 59 | 1.09 | 0.11513 +0.00069 −0.00076 | 83.68 +1.05 −0.85 | 0.403 +0.045 −0.059 | 4.05 +0.09 −0.08 | 2.200 +0.013 −0.012 | 13255 +160 −174 | ok, not converged, 59 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 59 times over 2.1 yr; T0 2460055.548027 ± 0.000113, P 1.21288625 ± 4.0e-7 d; χ²ᵣ 1.324, scatter 1.292 min (median error 1.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1028 ± 880 ms/yr (ΔBIC 2.269).

![O − C of HAT-P-23 b](figures/HAT-P-23_b_oc.svg)

![HAT-P-23 b folded, TESS](figures/HAT-P-23_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-23 b subtracted; 50,209 points over 763.239 d, white noise 2947 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 3.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.33665 d | 4542 | 3.36 | 7.925 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 20.07708 d | 2936 | 3.3 | 6.38 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 13.99173 d | 1988 | 5.75 | 6.081 | 5 | alias (single event: one transit carries 61% of the SNR²) |
| 7.593148 d | 1493 | 1.93 | 5.663 | 10 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?)) |
| 8.293482 d | 1540 | 2.68 | 5.495 | 8 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

