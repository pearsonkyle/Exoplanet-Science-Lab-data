# Kepler-1977

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122515768 | 3 | 2 min | 53,522 | 2459391 to 2460533 |
| Kepler | kplr001717722 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-1977 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 290 | folded (SNR 13.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 310 transits folded at one period: T0 2455713.79049 ± 0.0015, P 4.5370237 ± 0.0000165 d, 391 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1977 b subtracted; 53,260 points over 1142.48 d, white noise 43910 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 5.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.29653 d | 41360 | 0.635 | 6.236 | 3 | candidate |
| 0.9207185 d | 10360 | 0.338 | 6.013 | 80 | candidate |
| 1.841278 d | 9686 | 0.658 | 5.591 | 41 | candidate |
| 4.652044 d | 9479 | 1.46 | 5.469 | 18 | unstable |
| 2.493744 d | 10600 | 0.67 | 5.417 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1977 b subtracted; 62,969 points over 1421.15 d, white noise 864.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Listed: 0.9773047 d (184.6 ppm, SNR 12.4, 966 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9773047 d | 184.6 | 1.36 | 12.4 | 966 | threshold |
| 1.954618 d | 238.6 | 1.01 | 9.753 | 33 | alias |
| 2.931936 d | 251.2 | 1.06 | 8.675 | 68 | alias |
| 3.909238 d | 277.2 | 1.01 | 8.039 | 17 | alias |
| 4.886582 d | 287 | 1.16 | 8.005 | 98 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

