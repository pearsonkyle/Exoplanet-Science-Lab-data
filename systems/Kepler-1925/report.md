# Kepler-1925

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159177232 | 3 | 2 min | 47,698 | 2460480 to 2460559 |
| Kepler | kplr008880123 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1925 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 8.75) | — | 0.01548 +0.00098 −0.00098 | 88.74 +0.16 −0.15 | 0.751 +0.043 −0.063 | 34.01 +2.14 −1.92 | 7.186 +0.424 −0.401 | 240 +31 −29 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455679.25960 ± 0.00853, P 46.7153202 ± 0.000946 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1925 b folded, Kepler](figures/Kepler-1925_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1925 b subtracted; 47,433 points over 79.318 d, white noise 28930 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.68247 d | 8064 | 6.2 | 6.701 | 4 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 9.1) |
| 33.90894 d | 22420 | 4.56 | 6.571 | 1 |  (1 transit with data) |
| 10.40905 d | 9511 | 2.61 | 6.554 | 8 | candidate (single event: one transit carries 60% of the SNR²) |
| 22.25278 d | 10530 | 3.66 | 6.552 | 4 | candidate (single event: one transit carries 68% of the SNR²) |
| 18.06186 d | 8915 | 5.1 | 6.415 | 4 | candidate (one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1925 b subtracted; 64,600 points over 1459.45 d, white noise 407.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.08874 d | 210.7 | 2.06 | 5.752 | 38 | candidate |
| 5.551109 d | 141.7 | 0.603 | 5.246 | 0 |  (0 transits with data) |
| 8.586601 d | 159.9 | 0.698 | 5.143 | 0 |  (0 transits with data) |
| 10.57315 d | 141.5 | 1.01 | 4.925 | 8 | candidate |
| 6.086685 d | 83.03 | 1.64 | 4.821 | 211 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

