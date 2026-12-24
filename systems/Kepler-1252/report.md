# Kepler-1252

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268387099 | 4 | 2 min | 70,237 | 2460313 to 2460559 |
| Kepler | kplr009851662 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-1252 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 13.1) | — | 0.01351 +0.00063 −0.00064 | 88.96 +0.68 −0.73 | 0.445 +0.198 −0.278 | 24.47 +2.49 −3.62 | 4.267 +0.193 −0.168 | 183 +17 −17 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455691.12427 ± 0.00362, P 15.0539410 ± 0.000129 d, 171 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1252 b folded, Kepler](figures/Kepler-1252_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1252 b subtracted; 69,910 points over 246.347 d, white noise 15670 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.23. Listed: 63.61003 d (13530 ppm, SNR 8.424, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.70752 d | 13530 | 2.41 | 8.424 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 63.61003 d | 13530 | 2.41 | 8.424 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 13.63131 d | 7143 | 1.62 | 6.673 | 7 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 15, 3.6σ; another planet's transit or a gap's edge?)) |
| 20.00745 d | 7644 | 2.25 | 6.538 | 5 | alias (single event: one transit carries 72% of the SNR²) |
| 4.997517 d | 4380 | 1.16 | 5.829 | 20 | alias (one transit deviates (epoch 41, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1252 b subtracted; 51,557 points over 1459.45 d, white noise 290.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.17983 d | 93.74 | 2.29 | 5.606 | 82 | candidate |
| 10.7148 d | 85.44 | 2 | 5.297 | 101 | candidate |
| 3.571648 d | 58.57 | 1.37 | 5.134 | 227 | candidate |
| 4.973881 d | 76.65 | 0.94 | 4.776 | 0 |  (0 transits with data) |
| 12.64947 d | 131.2 | 0.781 | 4.638 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
