# Kepler-1169

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271354748 | 10 | 30 min, 10 min, 2 min | 88,235 | 2458683 to 2460559 |
| Kepler | kplr009717943 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1169 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 13.8) | — | 0.00759 +0.00033 −0.00034 | 86.46 +0.34 −0.34 | 0.762 +0.042 −0.049 | 12.31 +0.59 −0.56 | 2.503 +0.154 −0.150 | 58 +5 −5 | ok, 203 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 238 transits folded at one period: T0 2455690.90059 ± 0.00196, P 6.1100913 ± 0.0000282 d, 49.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1169 b folded, Kepler](figures/Kepler-1169_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1169 b subtracted; 87,758 points over 1875.84 d, white noise 2569 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.53443 d | 52460 | 0.385 | 22.94 | 0 | threshold (0 transits with data) |
| 58.37206 d | 31950 | 0.317 | 18.37 | 0 |  (0 transits with data) |
| 69.59265 d | 31500 | 0.317 | 18.33 | 0 |  (0 transits with data) |
| 95.27566 d | 31370 | 0.317 | 18.25 | 0 | alias (0 transits with data) |
| 92.78859 d | 30050 | 0.317 | 17.33 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1169 b subtracted; 65,034 points over 1470.42 d, white noise 89.33 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.838966 d | 9.908 | 10.8 | 10.43 | 744 | threshold |
| 3.67768 d | 11.28 | 9.67 | 7.938 | 371 | alias |
| 5.517154 d | 11.64 | 11 | 7.081 | 244 | alias |
| 16.53808 d | 23.85 | 6.79 | 6.762 | 84 | candidate |
| 9.195126 d | 14.01 | 10.2 | 6.433 | 151 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

