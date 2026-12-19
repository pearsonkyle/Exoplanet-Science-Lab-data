# Kepler-1377

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158986227 | 2 | 2 min | 30,500 | 2460480 to 2460559 |
| Kepler | kplr009825174 | 16 | 29 min | 63,167 | 2455003 to 2456424 |

## Kepler-1377 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 1757 | folded (SNR 17.7) | — | — | — | — | — | — | — | no posterior, 1721 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1880 transits folded at one period: T0 2455713.24629 ± 0.000942, P 0.7409274 ± 0.0000017 d, 154 ppm in the fold.

Kepler fit: The sampler stopped (time limit reached) with 1.3 effective samples: no uncertainties can be given. Run it for longer.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1377 b subtracted; 30,307 points over 79.3181 d, white noise 47200 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.15146 d | 14680 | 5.17 | 5.511 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 26.27311 d | 21190 | 5.28 | 5.302 | 2 | alias (single event: one transit carries 93% of the SNR²) |
| 0.567404 d | 10230 | 0.257 | 4.793 | 74 | candidate |
| 11.73105 d | 8862 | 5.15 | 4.656 | 4 | candidate |
| 0.604542 d | 9724 | 0.277 | 4.608 | 70 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1377 b subtracted; 62,939 points over 1421.2 d, white noise 484 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.1454 d | 229.9 | 1.57 | 6.058 | 62 | candidate |
| 6.135228 d | 97.61 | 2.08 | 5.447 | 213 | candidate |
| 2.255591 d | 67.28 | 1.37 | 5.033 | 445 | candidate |
| 2.647459 d | 68.05 | 1.57 | 5.014 | 480 | candidate |
| 1.127807 d | 54.74 | 0.963 | 4.84 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

