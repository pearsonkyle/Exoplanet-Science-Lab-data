# Kepler-1251

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26583618 | 2 | 2 min | 33,657 | 2460507 to 2460559 |
| Kepler | kplr011403389 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1251 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 13.1) | — | 0.01949 +0.00121 −0.00104 | 89.25 +0.14 −0.13 | 0.771 +0.061 −0.082 | 59.00 +6.06 −5.56 | 3.958 +0.191 −0.409 | 380 +49 −39 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455688.00146 ± 0.00278, P 45.0904154 ± 0.000297 d, 342 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1251 b folded, Kepler](figures/Kepler-1251_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1251 b subtracted; 33,492 points over 52.654 d, white noise 19390 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.2783 d | 16410 | 0.968 | 5.769 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 14.30624 d | 9107 | 1.47 | 5.533 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 5.432654 d | 9030 | 0.611 | 5.3 | 9 | candidate |
| 13.14096 d | 12030 | 0.98 | 5.173 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 24.33512 d | 11950 | 1.42 | 5.089 | 2 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1251 b subtracted; 64,582 points over 1459.45 d, white noise 305.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.27061 d | 178.2 | 0.632 | 6.765 | 0 |  (0 transits with data) |
| 25.15717 d | 171.9 | 1.32 | 5.892 | 35 | candidate |
| 7.326339 d | 110.4 | 0.876 | 5.731 | 0 |  (0 transits with data) |
| 2.567638 d | 68.72 | 0.758 | 5.663 | 0 |  (0 transits with data) |
| 25.64375 d | 132.6 | 1.93 | 5.593 | 54 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

