# Kepler-1747

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164670571 | 2 | 2 min | 29,965 | 2460480 to 2460559 |
| Kepler | kplr008935810 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1747 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 208 | folded (SNR 34.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 226 transits folded at one period: T0 2455712.09311 ± 0.00143, P 6.2303496 ± 0.0000217 d, 1200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1747 b subtracted; 29,788 points over 79.3176 d, white noise 47500 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8210457 d | 14280 | 0.316 | 5.893 | 51 | candidate |
| 1.685307 d | 15790 | 0.39 | 5.164 | 26 | candidate |
| 1.260401 d | 10500 | 0.651 | 5.083 | 34 | candidate |
| 3.965169 d | 21020 | 0.531 | 5.025 | 10 | candidate |
| 1.513133 d | 13010 | 0.5 | 4.997 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1747 b subtracted; 62,978 points over 1421.2 d, white noise 953.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.383612 d | 281.1 | 0.29 | 5.516 | 0 |  (0 transits with data) |
| 6.536065 d | 227.2 | 1.16 | 5.435 | 73 | unstable |
| 2.884107 d | 216.6 | 0.563 | 5.399 | 0 |  (0 transits with data) |
| 1.609618 d | 181.6 | 0.427 | 5.302 | 0 |  (0 transits with data) |
| 0.5790543 d | 103.9 | 0.445 | 5.146 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

