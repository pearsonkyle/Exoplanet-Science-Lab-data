# Kepler-727

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271351820 | 2 | 2 min | 35,630 | 2460507 to 2460559 |
| Kepler | kplr008826878 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-727 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 260 | folded (SNR 47.8) | — | 0.02229 +0.00031 −0.00029 | 89.64 +0.25 −0.41 | 0.083 +0.094 −0.058 | 13.38 +0.17 −0.20 | 2.995 +0.035 −0.036 | 497 +14 −13 | ok, 255 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 280 transits folded at one period: T0 2455695.34071 ± 0.00231, P 5.1544708 ± 0.0000282 d, 569 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-727 b folded, Kepler](figures/Kepler-727_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-727 b subtracted; 35,467 points over 52.654 d, white noise 29980 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.8808 d | 8988 | 0.909 | 5.874 | 18 | candidate |
| 15.37689 d | 19280 | 1.19 | 5.807 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.56325 d | 11830 | 0.545 | 5.789 | 17 | alias |
| 1.099398 d | 6982 | 0.561 | 5.788 | 47 | candidate |
| 1.280892 d | 7273 | 0.64 | 5.711 | 37 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-727 b subtracted; 64,557 points over 1459.45 d, white noise 391 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.43947 d | 382.2 | 1.65 | 5.879 | 14 | candidate |
| 1.121218 d | 85.57 | 0.356 | 5.588 | 0 |  (0 transits with data) |
| 1.421544 d | 72.54 | 0.541 | 5.194 | 0 |  (0 transits with data) |
| 4.232725 d | 80.13 | 1.21 | 4.996 | 148 | alias |
| 1.789626 d | 95.14 | 0.351 | 4.929 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

