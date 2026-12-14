# Kepler-1194

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137317096 | 1 | 2 min | 17,044 | 2460313 to 2460340 |
| Kepler | kplr002990873 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 17.7) | — | 0.01616 +0.00056 −0.00062 | 88.41 +0.16 −0.15 | 0.803 +0.033 −0.035 | 28.92 +1.87 −1.61 | 2.661 +0.115 −0.109 | 261 +18 −20 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455699.09910 ± 0.00217, P 16.2238969 ± 0.0000835 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1194 b folded, Kepler](figures/Kepler-1194_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1194 b subtracted; 16,936 points over 26.6623 d, white noise 12320 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5225504 d | 4702 | 1.91 | 7.301 | 45 | threshold |
| 12.19896 d | 4381 | 7.11 | 6.269 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 0.696541 d | 4482 | 1.92 | 6.157 | 35 | alias |
| 0.8713725 d | 4273 | 2.14 | 5.903 | 29 | candidate |
| 1.044896 d | 5157 | 2.03 | 5.857 | 23 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1194 b subtracted; 64,588 points over 1459.45 d, white noise 232.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.423222 d | 78.44 | 0.338 | 5.91 | 0 |  (0 transits with data) |
| 2.247246 d | 54.59 | 0.608 | 5.688 | 0 |  (0 transits with data) |
| 1.938689 d | 55.53 | 0.492 | 5.61 | 0 |  (0 transits with data) |
| 4.543193 d | 66.98 | 0.769 | 5.513 | 0 |  (0 transits with data) |
| 0.8476595 d | 36.53 | 0.48 | 5.508 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

