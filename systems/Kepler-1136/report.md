# Kepler-1136

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164671623 | 2 | 2 min | 29,891 | 2460480 to 2460533 |
| Kepler | kplr008282651 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1136 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 567 | folded (SNR 31.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 609 transits folded at one period: T0 2455693.65046 ± 0.00112, P 2.3617193 ± 0.00000625 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1136 b subtracted; 29,697 points over 53.2487 d, white noise 28630 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.618944 d | 14020 | 0.577 | 5.409 | 10 | candidate |
| 0.7955896 d | 6323 | 0.464 | 5.15 | 54 | candidate |
| 2.032031 d | 10210 | 0.439 | 5.064 | 21 | candidate |
| 2.952911 d | 10870 | 0.537 | 4.993 | 15 | candidate |
| 0.7521295 d | 6834 | 0.351 | 4.843 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1136 b subtracted; 64,589 points over 1459.41 d, white noise 483.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.162857 d | 292.2 | 0.604 | 10.51 | 0 | threshold (0 transits with data) |
| 8.325705 d | 284 | 0.689 | 7.657 | 0 | alias (0 transits with data) |
| 2.081444 d | 133.5 | 0.691 | 7.227 | 0 | alias (0 transits with data) |
| 16.65153 d | 369.7 | 0.669 | 6.988 | 0 |  (0 transits with data) |
| 12.48866 d | 343.9 | 0.559 | 6.869 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

