# K2-220

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266012991 | 3 | 2 min | 41,535 | 2459448 to 2460233 |
| K2 | ktwo220621788 | 1 | 29 min | 3,275 | 2457393 to 2457471 |

## K2-220 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.43) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 6 | 6.3 | 0.02254 +0.00064 −0.00058 | 88.33 +0.18 −0.17 | 0.665 +0.044 −0.051 | 22.80 +1.02 −0.89 | 3.563 +0.110 −0.123 | 508 +29 −26 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.43; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457442.318517 ± 0.001390, P 13.68380157 ± 9.1e-4 d; χ²ᵣ 0.7603, scatter 11.35 min (median error 6.3 min). No flag.

![O − C of K2-220 b](figures/K2-220_b_oc.svg)

![K2-220 b folded, K2](figures/K2-220_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-220 b subtracted; 41,379 points over 785.108 d, white noise 2096 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.77362 d | 11460 | 6.38 | 18.66 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 13.4σ (11365 and 1687 ppm): an eclipsing binary at 53.5472 d?) |
| 26.30567 d | 9486 | 1.93 | 18.46 | 1 |  (1 transit with data; odd/even depths differ by 11.0σ (9606 and 2179 ppm): an eclipsing binary at 52.6113 d?) |
| 37.3812 d | 9759 | 2.15 | 18.26 | 1 |  (1 transit with data; odd/even depths differ by 11.0σ (9639 and 2247 ppm): an eclipsing binary at 74.7624 d?) |
| 12.79254 d | 9629 | 2.2 | 18.17 | 1 |  (1 transit with data; odd/even depths differ by 6.3σ (9667 and 1393 ppm): an eclipsing binary at 25.5851 d?) |
| 25.60593 d | 4128 | 1.67 | 15.5 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 7.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-220 b subtracted; 3,168 points over 77.8448 d, white noise 79.62 ppm; periods 0.5 to 38.922 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.12921 d | 1979 | 0.63 | 15.41 | 0 | residue (0 transits with data) |
| 23.61238 d | 2128 | 1.14 | 14.88 | 0 | residue (0 transits with data) |
| 9.810522 d | 1707 | 0.49 | 14.86 | 0 |  (0 transits with data) |
| 19.61586 d | 1933 | 1.3 | 14.38 | 0 | residue (0 transits with data) |
| 27.5003 d | 882.5 | 4.58 | 12.46 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
