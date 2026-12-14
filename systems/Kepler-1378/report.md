# Kepler-1378

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169459324 | 1 | 2 min | 18,356 | 2460340 to 2460367 |
| Kepler | kplr005209845 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1378 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 17.6) | — | 0.02612 +0.00106 −0.00105 | 89.13 +0.28 −0.20 | 0.477 +0.090 −0.138 | 31.25 +1.56 −1.42 | 2.659 +0.087 −0.095 | 682 +57 −54 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455810.04039 ± 0.00221, P 11.9540111 ± 0.000074 d, 678 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1378 b folded, Kepler](figures/Kepler-1378_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1378 b subtracted; 17,587 points over 27.5946 d, white noise 398100 ppm; periods 0.5 to 13.797 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.683382 d | 309800 | 1.8 | 5.207 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 8.224601 d | 152700 | 5.01 | 4.997 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 3.355025 d | 285600 | 0.429 | 4.594 | 7 | candidate |
| 6.776139 d | 147700 | 4.08 | 4.455 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 5.251408 d | 241100 | 0.698 | 4.427 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1378 b subtracted; 54,817 points over 1238.54 d, white noise 764.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.80171 d | 567.9 | 3.41 | 6.241 | 13 | candidate |
| 11.27886 d | 314.6 | 1.21 | 5.638 | 31 | alias |
| 2.566287 d | 193.5 | 0.66 | 5.488 | 0 |  (0 transits with data) |
| 1.633559 d | 128.1 | 0.954 | 5.453 | 0 |  (0 transits with data) |
| 5.002538 d | 274.4 | 0.586 | 5.26 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

