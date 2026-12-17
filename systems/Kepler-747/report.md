# Kepler-747

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121602473 | 2 | 2 min | 33,481 | 2460480 to 2460533 |
| Kepler | kplr005780460 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-747 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 34 | 4.77 | 0.06430 +0.00027 −0.00026 | 89.99 +0.01 −0.01 | 0.010 +0.010 −0.007 | 38.88 +0.01 −0.01 | 7.449 +0.003 −0.003 | 4134 +34 −33 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.7 yr; T0 2455671.153012 ± 0.000691, P 35.61761860 ± 6.2e-5 d; χ²ᵣ 1.492, scatter 5.943 min (median error 4.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16210 ± 10200 ms/yr (ΔBIC -0.2129).

![O − C of Kepler-747 b](figures/Kepler-747_b_oc.svg)

**Velocities:** no velocities.

![Kepler-747 b folded, Kepler](figures/Kepler-747_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-747 b subtracted; 33,242 points over 53.2489 d, white noise 49510 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.25. Listed: 26.55479 d (35760 ppm, SNR 8.691, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.55479 d | 35760 | 3.44 | 8.691 | 2 | threshold (single event: one transit carries 74% of the SNR²) |
| 24.09785 d | 40540 | 3.43 | 7.523 | 1 |  (1 transit with data) |
| 25.93115 d | 27790 | 3.52 | 7.159 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (40218 and 13529 ppm): an eclipsing binary at 51.8623 d?) |
| 14.64873 d | 27510 | 2.91 | 6.9 | 3 | alias (single event: one transit carries 87% of the SNR²; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (15057 and 42463 ppm): an eclipsing binary at 29.2975 d?) |
| 15.98435 d | 21560 | 3.56 | 6.818 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (5666 and 29279 ppm): an eclipsing binary at 31.9687 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-747 b subtracted; 62,943 points over 1421.2 d, white noise 520.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.454232 d | 208.3 | 0.765 | 5.968 | 0 |  (0 transits with data) |
| 25.38582 d | 225.9 | 2.42 | 5.964 | 53 | candidate |
| 8.938051 d | 191.9 | 1.23 | 5.787 | 71 | alias |
| 25.10288 d | 208.6 | 2.61 | 5.775 | 54 | candidate |
| 10.72284 d | 142 | 2.42 | 5.601 | 118 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

