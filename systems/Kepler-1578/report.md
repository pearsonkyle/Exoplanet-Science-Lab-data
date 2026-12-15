# Kepler-1578

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158662813 | 3 | 2 min | 45,708 | 2460480 to 2460559 |
| Kepler | kplr010526887 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1578 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 923 | folded (SNR 13.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 989 transits folded at one period: T0 2455693.57858 ± 0.00162, P 1.4508827 ± 0.00000557 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1578 b subtracted; 45,422 points over 79.318 d, white noise 23940 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.17449 d | 12900 | 0.876 | 6.363 | 8 | candidate |
| 5.088224 d | 9871 | 0.681 | 5.713 | 14 | alias |
| 28.91776 d | 16230 | 1.24 | 5.352 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 0.7460245 d | 5229 | 0.304 | 5.207 | 86 | candidate |
| 1.299313 d | 3942 | 0.825 | 4.921 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1578 b subtracted; 64,597 points over 1459.45 d, white noise 418.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.54843 d | 155.3 | 1.24 | 5.9 | 63 | candidate |
| 0.5816422 d | 84.19 | 0.197 | 5.425 | 0 |  (0 transits with data) |
| 1.300504 d | 82.43 | 0.444 | 5.3 | 0 |  (0 transits with data) |
| 2.281015 d | 70.64 | 0.971 | 5.109 | 0 |  (0 transits with data) |
| 0.5248736 d | 63.56 | 0.275 | 5.085 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

