# Kepler-1281

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27458799 | 2 | 2 min | 32,668 | 2460507 to 2460559 |
| Kepler | kplr011037511 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-1281 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 1.39) | — | — | — | — | — | — | — | not run |
| Kepler | 420 | folded (SNR 16.5) | — | 0.01725 +0.00086 −0.00080 | 86.66 +0.90 −0.73 | 0.612 +0.086 −0.139 | 10.45 +0.86 −0.72 | 1.860 +0.106 −0.103 | 298 +30 −27 | ok, 416 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 451 transits folded at one period: T0 2455714.69746 ± 0.0017, P 3.1160310 ± 0.0000129 d, 262 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1281 b folded, Kepler](figures/Kepler-1281_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1281 b subtracted; 32,505 points over 52.6541 d, white noise 63910 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.853532 d | 25610 | 0.373 | 5.481 | 18 | candidate |
| 2.899279 d | 18720 | 0.816 | 5.226 | 14 | unstable |
| 2.360805 d | 22240 | 0.447 | 5.213 | 18 | candidate |
| 7.244112 d | 20600 | 1.11 | 5.028 | 8 | candidate |
| 5.976512 d | 20720 | 0.924 | 4.935 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1281 b subtracted; 62,948 points over 1421.2 d, white noise 564.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.63292 d | 209.5 | 1.69 | 5.631 | 86 | candidate |
| 1.465768 d | 137.8 | 0.324 | 5.262 | 0 |  (0 transits with data) |
| 1.090968 d | 97.42 | 0.399 | 4.74 | 0 |  (0 transits with data) |
| 2.488792 d | 116.6 | 0.581 | 4.538 | 0 |  (0 transits with data) |
| 2.272198 d | 97.13 | 0.753 | 4.482 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

