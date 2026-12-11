# K2-400

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 345034874 | 6 | 2 min, 10 min, 3 min | 64,947 | 2458518 to 2461063 |
| K2 | ktwo248518307 | 1 | 29 min | 3,399 | 2457906 to 2457985 |

## K2-400 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.85) | — | — | — | — | — | — | — | not run |
| K2 | 20 | folded (SNR 12.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.85; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 20 transits folded at one period: T0 2457947.27181 ± 0.00102, P 3.8650530 ± 0.000172 d, 1020 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-400 b subtracted; 64,707 points over 2545.1 d, white noise 5761 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 7.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.73901 d | 3865 | 0.628 | 6.105 | 6 | candidate |
| 36.82246 d | 4315 | 0.915 | 6.073 | 3 | candidate |
| 14.35478 d | 5177 | 0.244 | 5.769 | 7 | candidate |
| 2.465912 d | 1025 | 1.02 | 5.586 | 42 | alias |
| 0.7233431 d | 1848 | 0.083 | 5.359 | 57 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-400 b subtracted; 3,292 points over 79.1733 d, white noise 336.5 ppm; periods 0.5 to 39.587 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.31149 d | 7476 | 2.27 | 27.94 | 1 | threshold (1 transit with data; odd/even depths differ by 17.0σ (271 and 7425 ppm): an eclipsing binary at 68.6230 d?) |
| 25.57473 d | 7031 | 2.84 | 27.79 | 1 | alias (1 transit with data) |
| 24.47233 d | 7261 | 2.39 | 27.76 | 1 | alias (1 transit with data) |
| 37.67908 d | 7423 | 2.34 | 27.7 | 1 | alias (1 transit with data) |
| 39.33787 d | 6984 | 3.06 | 27.61 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

