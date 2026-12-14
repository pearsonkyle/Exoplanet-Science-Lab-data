# Kepler-1116

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63076026 | 2 | 2 min | 35,217 | 2460507 to 2460559 |
| Kepler | kplr008233702 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1116 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 19.2) | — | 0.02243 +0.00085 −0.00077 | 89.52 +0.31 −0.29 | 0.452 +0.182 −0.279 | 54.20 +5.28 −7.02 | 5.396 +0.099 −0.095 | 503 +39 −34 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455676.10687 ± 0.00471, P 41.6976354 ± 0.000466 d, 462 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1116 b folded, Kepler](figures/Kepler-1116_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1116 b subtracted; 35,043 points over 52.6538 d, white noise 25640 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.538519 d | 20650 | 0.774 | 6.099 | 4 | candidate |
| 15.55645 d | 8081 | 6.07 | 6.028 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 17.61206 d | 8132 | 5.75 | 5.861 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 13.22269 d | 17480 | 1.42 | 5.716 | 4 | alias |
| 7.157254 d | 12760 | 1.42 | 5.603 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1116 b subtracted; 64,583 points over 1459.45 d, white noise 406.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.923672 d | 164.6 | 0.519 | 5.968 | 0 |  (0 transits with data) |
| 2.461848 d | 118.2 | 0.442 | 5.622 | 0 |  (0 transits with data) |
| 19.89609 d | 173.9 | 1.68 | 5.534 | 63 | candidate |
| 17.99867 d | 138.5 | 2.25 | 5.502 | 75 | candidate |
| 1.662224 d | 79.65 | 0.618 | 5.364 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

