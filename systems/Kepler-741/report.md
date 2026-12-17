# Kepler-741

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159050690 | 2 | 2 min | 30,663 | 2460480 to 2460559 |
| Kepler | kplr009825625 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-741 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 188 | folded (SNR 46.2) | — | 0.02177 +0.00040 −0.00040 | 87.32 +0.67 −0.52 | 0.553 +0.071 −0.109 | 11.89 +0.83 −0.70 | 3.887 +0.038 −0.033 | 474 +18 −17 | ok, 184 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455691.51519 ± 0.00338, P 7.0390183 ± 0.0000564 d, 447 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-741 b folded, Kepler](figures/Kepler-741_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-741 b subtracted; 30,488 points over 79.3181 d, white noise 26970 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.250246 d | 10940 | 0.517 | 5.203 | 10 | candidate |
| 26.20776 d | 16250 | 1.21 | 5.194 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 2.093975 d | 6177 | 0.749 | 5.026 | 20 | candidate |
| 1.475672 d | 5793 | 0.606 | 5.021 | 28 | candidate |
| 2.747137 d | 5764 | 1.18 | 4.972 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-741 b subtracted; 64,561 points over 1459.45 d, white noise 323.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.96409 d | 257.2 | 1.92 | 5.927 | 19 | candidate |
| 4.972065 d | 69.81 | 1.44 | 5.356 | 249 | candidate |
| 3.822826 d | 87.64 | 0.713 | 5.322 | 0 |  (0 transits with data) |
| 4.070934 d | 63.84 | 1.35 | 5.178 | 242 | candidate |
| 2.983237 d | 56.96 | 1.12 | 4.984 | 166 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

