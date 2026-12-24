# K2-153

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 397056271 | 2 | 2 min | 26,484 | 2459553 to 2460799 |
| K2 | ktwo201598502 | 1 | 29 min | 2,394 | 2457583 to 2457652 |

## K2-153 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 6 | 13.1 | 0.03560 +0.00150 −0.00137 | 89.24 +0.44 −0.33 | 0.332 +0.139 −0.193 | 24.98 +0.49 −0.47 | 2.248 +0.100 −0.118 | 1267 +109 −96 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.1 yr; T0 2457633.522947 ± 0.002190, P 7.51552894 ± 1.0e-3 d; χ²ᵣ 0.5287, scatter 8.419 min (median error 13.1 min). No flag.

![O − C of K2-153 b](figures/K2-153_b_oc.svg)

![K2-153 b folded, K2](figures/K2-153_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-153 b subtracted; 26,355 points over 1245.5 d, white noise 8913 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.36. Listed: 13.5382 d (11790 ppm, SNR 8.615, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.5382 d | 11790 | 2.17 | 8.615 | 2 | candidate (single event: one transit carries 93% of the SNR²) |
| 13.25015 d | 11790 | 2.17 | 8.615 | 2 | alias (single event: one transit carries 93% of the SNR²) |
| 13.11049 d | 11870 | 1.81 | 8.596 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 13.39244 d | 11870 | 1.81 | 8.596 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 10.14371 d | 5315 | 1.84 | 7.415 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 122, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-153 b subtracted; 2,331 points over 69.0389 d, white noise 343.8 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 3.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.481935 d | 326.5 | 3.65 | 5.94 | 8 | alias |
| 19.54964 d | 533.1 | 2.72 | 5.646 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 1.632019 d | 599.6 | 0.346 | 5.549 | 0 |  (0 transits with data) |
| 5.163065 d | 861.3 | 0.711 | 5.444 | 0 |  (0 transits with data) |
| 1.189019 d | 174.9 | 2.25 | 5.439 | 41 | candidate |

![Periodogram, K2](figures/residual_k2.svg)
