# K2-126

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422349422 | 1 | 2 min | 11,477 | 2460775 to 2460799 |
| K2 | ktwo212460519 | 2 | 29 min, 59 s | 100,280 | 2457217 to 2458247 |

## K2-126 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 9 | 5.12 | 0.02722 +0.00072 −0.00071 | 89.02 +0.24 −0.18 | 0.382 +0.063 −0.091 | 21.76 +0.36 −0.34 | 2.555 +0.072 −0.066 | 741 +40 −38 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2457260.726896 ± 0.001060, P 7.38595213 ± 4.0e-4 d; χ²ᵣ 1.353, scatter 4.968 min (median error 5.12 min). No flag.

![O − C of K2-126 b](figures/K2-126_b_oc.svg)

**Transits and velocities in one fit** (4 velocities: HARPS post-2015, 4; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6 · DACE): the amplitude is not measured: K < 144.5 m/s, mass < 1.096 M Jup (95%), e held.

![K2-126 b folded, K2](figures/K2-126_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-126 b subtracted; 11,400 points over 23.7109 d, white noise 2451 ppm; periods 0.5 to 10.732 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.671968 d | 2641 | 0.306 | 5.757 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.053144 d | 1733 | 0.297 | 5.289 | 8 | candidate |
| 1.622831 d | 1088 | 0.538 | 5.241 | 11 | candidate |
| 5.589547 d | 1379 | 1.19 | 5.144 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 3.245401 d | 1638 | 0.392 | 4.962 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-126 b subtracted; 99,994 points over 1029.09 d, white noise 3788 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.63. Listed: 88.53317 d (1938 ppm, SNR 33.94, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.53317 d | 1938 | 6.64 | 33.94 | 2 | threshold (single event: one transit carries 99% of the SNR²) |
| 81.15475 d | 1909 | 6.64 | 33.93 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 83.28606 d | 1862 | 5.15 | 31.31 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 90.85507 d | 1871 | 4.75 | 30.57 | 2 | untested (single event: one transit carries 100% of the SNR²) |
| 62.46723 d | 953.3 | 7.83 | 27.59 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.5σ; odd/even depths differ by 21.6σ (80 and 1933 ppm): an eclipsing binary at 124.9345 d?) |

![Periodogram, K2](figures/residual_k2.svg)
