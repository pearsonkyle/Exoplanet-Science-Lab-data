# Kepler-738

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158490928 | 2 | 2 min | 29,765 | 2460480 to 2460559 |
| Kepler | kplr009761882 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-738 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.37) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 27.5) | — | 0.02792 +0.00074 −0.00080 | 89.00 +0.13 −0.12 | 0.655 +0.048 −0.057 | 37.62 +1.99 −1.88 | 3.950 +0.115 −0.103 | 780 +42 −44 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455695.14482 ± 0.00327, P 24.5872196 ± 0.000191 d, 689 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-738 b folded, Kepler](figures/Kepler-738_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-738 b subtracted; 29,602 points over 79.3179 d, white noise 41290 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.583638 d | 7005 | 1.32 | 9.135 | 70 | threshold |
| 0.8747925 d | 7776 | 1.39 | 8.544 | 47 | threshold |
| 0.7294894 d | 6711 | 1.43 | 8.103 | 57 | threshold |
| 1.167446 d | 8683 | 1.2 | 7.543 | 35 | alias |
| 1.021502 d | 7240 | 1.24 | 7.069 | 42 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-738 b subtracted; 64,575 points over 1459.45 d, white noise 456.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.357779 d | 164 | 0.301 | 5.9 | 0 |  (0 transits with data) |
| 2.228801 d | 110.1 | 0.511 | 5.291 | 0 |  (0 transits with data) |
| 2.003164 d | 118.9 | 0.386 | 5.283 | 0 |  (0 transits with data) |
| 17.4577 d | 233.6 | 0.874 | 5.255 | 0 |  (0 transits with data) |
| 2.736205 d | 126.1 | 0.465 | 5.242 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

