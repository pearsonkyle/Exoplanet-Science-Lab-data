# Kepler-1368

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006294819 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1368 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1679 | folded (SNR 18.6) | — | 0.01304 +0.00038 −0.00042 | 87.15 +2.05 −2.68 | 0.149 +0.134 −0.106 | 3.00 +0.12 −0.13 | 1.748 +0.076 −0.071 | 170 +10 −11 | ok, 1671 windows |

Kepler: too shallow to time transit by transit; all 1796 transits folded at one period: T0 2455804.51211 ± 0.00153, P 0.6756477 ± 0.00000289 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1368 b folded, Kepler](figures/Kepler-1368_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1368 b subtracted; 54,799 points over 1238.54 d, white noise 583.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.758258 d | 146.9 | 0.994 | 5.406 | 7 | candidate |
| 2.850442 d | 111.3 | 1.27 | 5.269 | 228 | candidate |
| 2.23442 d | 138.5 | 0.628 | 5.195 | 0 |  (0 transits with data) |
| 0.602136 d | 110.6 | 0.246 | 5.042 | 0 |  (0 transits with data) |
| 1.427858 d | 65.31 | 1.44 | 4.699 | 738 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

