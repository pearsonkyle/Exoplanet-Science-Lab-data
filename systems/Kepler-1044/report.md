# Kepler-1044

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009834040 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1044 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 199 | folded (SNR 31) | — | 0.02210 +0.00125 −0.00155 | 87.07 +1.50 −1.19 | 0.713 +0.110 −0.273 | 13.97 +3.65 −2.49 | 2.725 +0.073 −0.092 | 488 +57 −66 | ok, 187 windows |

Kepler: too shallow to time transit by transit; all 214 transits folded at one period: T0 2455693.78256 ± 0.00222, P 6.7740835 ± 0.0000356 d, 444 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1044 b folded, Kepler](figures/Kepler-1044_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1044 b subtracted; 64,593 points over 1459.45 d, white noise 412.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.255866 d | 126.5 | 1.91 | 6.577 | 142 | candidate |
| 3.375067 d | 122 | 0.578 | 5.759 | 0 |  (0 transits with data) |
| 72.70707 d | 209.4 | 4.45 | 5.65 | 17 | candidate |
| 3.148973 d | 90.34 | 0.816 | 5.232 | 0 |  (0 transits with data) |
| 6.539446 d | 102.4 | 1.33 | 5.203 | 133 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

