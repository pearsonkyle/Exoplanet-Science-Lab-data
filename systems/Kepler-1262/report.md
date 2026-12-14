# Kepler-1262

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158794459 | 3 | 2 min | 48,808 | 2460480 to 2460559 |
| Kepler | kplr006767840 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1262 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 156 | folded (SNR 17.1) | — | 0.01633 +0.00082 −0.00085 | 88.24 +0.95 −0.74 | 0.582 +0.132 −0.277 | 18.81 +2.81 −2.43 | 2.914 +0.194 −0.116 | 267 +27 −27 | ok, 150 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455694.26419 ± 0.00246, P 8.6789695 ± 0.0000507 d, 241 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1262 b folded, Kepler](figures/Kepler-1262_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1262 b subtracted; 48,537 points over 79.3178 d, white noise 30670 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.3778 d | 15060 | 2.04 | 6.13 | 3 | candidate |
| 0.9637378 d | 4787 | 0.632 | 5.29 | 69 | candidate |
| 1.014408 d | 4385 | 0.772 | 5.285 | 68 | candidate |
| 4.624293 d | 8030 | 0.978 | 5.234 | 16 | candidate |
| 1.496115 d | 3689 | 1.49 | 5.18 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1262 b subtracted; 64,560 points over 1459.45 d, white noise 366.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.518906 d | 133.6 | 0.198 | 6.037 | 0 |  (0 transits with data) |
| 6.882524 d | 143 | 0.782 | 6.032 | 0 |  (0 transits with data) |
| 34.78882 d | 182.3 | 2.31 | 5.765 | 36 | candidate |
| 2.669316 d | 89.63 | 0.62 | 5.363 | 0 |  (0 transits with data) |
| 8.099214 d | 106.1 | 1.19 | 5.12 | 71 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

