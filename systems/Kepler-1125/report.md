# Kepler-1125

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184009076 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005546761 | 20 | 29 min, 59 s | 440,238 | 2454965 to 2456424 |

## Kepler-1125 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 15.2) | — | 0.01518 +0.00049 −0.00049 | 89.62 +0.28 −0.37 | 0.161 +0.146 −0.117 | 24.09 +0.99 −1.03 | 5.568 +0.201 −0.191 | 230 +15 −15 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 68 transits folded at one period: T0 2455689.06942 ± 0.00501, P 17.6699162 ± 0.00021 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1125 b folded, Kepler](figures/Kepler-1125_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1125 b subtracted; 36,402 points over 52.6538 d, white noise 32390 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7069622 d | 4590 | 1.7 | 6.377 | 71 | alias |
| 0.5298643 d | 4324 | 1.21 | 6.016 | 96 | candidate |
| 3.71869 d | 6532 | 2.92 | 5.413 | 14 | candidate |
| 16.73522 d | 15810 | 2.22 | 5.187 | 3 | unstable (single event: one transit carries 60% of the SNR²) |
| 1.060817 d | 5400 | 1.14 | 5.163 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1125 b subtracted; 438,943 points over 1459.46 d, white noise 359.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.827342 d | 145.1 | 0.794 | 5.707 | 35 | candidate |
| 6.766766 d | 137.6 | 0.759 | 5.646 | 38 | candidate |
| 4.201293 d | 126.4 | 0.533 | 5.618 | 67 | candidate |
| 4.056749 d | 74.81 | 1.51 | 5.606 | 235 | alias |
| 0.540792 d | 63.69 | 0.252 | 5.388 | 512 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

