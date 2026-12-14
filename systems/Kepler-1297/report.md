# Kepler-1297

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159225841 | 2 | 2 min | 30,902 | 2460480 to 2460559 |
| Kepler | kplr010070468 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1297 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 4.2) | — | — | — | — | — | — | — | not run |
| Kepler | 795 | folded (SNR 13.9) | — | 0.00829 +0.00035 −0.00036 | 85.03 +2.99 −2.54 | 0.347 +0.157 −0.205 | 3.98 +0.20 −0.18 | 3.051 +0.190 −0.143 | 69 +6 −6 | ok, 776 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 853 transits folded at one period: T0 2455694.33818 ± 0.0024, P 1.6818878 ± 0.00000959 d, 66.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1297 b folded, Kepler](figures/Kepler-1297_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1297 b subtracted; 30,729 points over 79.3181 d, white noise 20900 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.05238 d | 4593 | 6.02 | 4.974 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 6.518183 d | 3174 | 3.98 | 4.771 | 9 | candidate |
| 4.615908 d | 6161 | 1.05 | 4.584 | 10 | candidate |
| 1.448057 d | 4982 | 0.555 | 4.557 | 27 | candidate |
| 1.238222 d | 4864 | 0.449 | 4.473 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1297 b subtracted; 64,584 points over 1459.45 d, white noise 283.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.522465 d | 102.6 | 1.04 | 5.499 | 18 | candidate |
| 2.663055 d | 89.12 | 0.348 | 5.347 | 0 |  (0 transits with data) |
| 8.901907 d | 63.44 | 2.3 | 5.277 | 150 | candidate |
| 0.934726 d | 53.42 | 0.337 | 5.238 | 0 |  (0 transits with data) |
| 1.271 d | 45.9 | 0.532 | 4.861 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

