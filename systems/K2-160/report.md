# K2-160

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349456525 | 2 | 2 min | 25,818 | 2459554 to 2460799 |
| K2 | ktwo201227197 | 1 | 29 min | 2,420 | 2457583 to 2457652 |

## K2-160 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 6.3) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 14 | 4.95 | 0.03280 +0.00065 −0.00063 | 86.16 +0.26 −0.28 | 0.737 +0.028 −0.030 | 11.01 +0.38 −0.41 | 1.865 +0.050 −0.045 | 1076 +43 −41 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 0.2 yr; T0 2457626.430156 ± 0.001010, P 3.70582993 ± 2.4e-4 d; χ²ᵣ 1.947, scatter 6.805 min (median error 4.95 min). No flag.

No period stands out in the O − C.

![O − C of K2-160 b](figures/K2-160_b_oc.svg)

![K2-160 b folded, K2](figures/K2-160_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-160 b subtracted; 25,685 points over 1244.94 d, white noise 3607 ppm; periods 0.5 to 23.862 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.45076 d | 2097 | 6.16 | 6.658 | 2 | candidate (single event: one transit carries 100% of the SNR²) |
| 8.739703 d | 872.7 | 6.23 | 6.442 | 5 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |
| 5.011708 d | 1960 | 0.659 | 5.681 | 8 | candidate |
| 6.959565 d | 1662 | 1.25 | 5.642 | 6 | candidate |
| 2.812454 d | 1459 | 0.775 | 5.611 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-160 b subtracted; 2,354 points over 69.0389 d, white noise 116.8 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 5.11. Listed: 17.20889 d (1014 ppm, SNR 16.99, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.20889 d | 1014 | 2.95 | 16.99 | 4 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 80.0) |
| 27.32222 d | 1704 | 2.73 | 15.95 | 1 |  (1 transit with data) |
| 20.14999 d | 1230 | 2.99 | 15.05 | 3 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 8.5σ (250 and 1507 ppm): an eclipsing binary at 40.3000 d?) |
| 17.87601 d | 741.6 | 3.16 | 13.74 | 4 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (382 and 1088 ppm): an eclipsing binary at 35.7520 d?) |
| 16.64035 d | 1309 | 0.834 | 12.5 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
