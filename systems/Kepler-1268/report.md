# Kepler-1268

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158630552 | 2 | 2 min | 30,035 | 2460480 to 2460533 |
| Kepler | kplr007515762 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1268 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 9.64) | — | 0.01386 +0.00072 −0.00068 | 89.59 +0.27 −0.39 | 0.301 +0.228 −0.199 | 42.49 +2.41 −4.37 | 7.085 +0.240 −0.224 | 192 +21 −18 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455703.24765 ± 0.00784, P 40.9904889 ± 0.000763 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1268 b folded, Kepler](figures/Kepler-1268_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1268 b subtracted; 29,843 points over 53.2489 d, white noise 36340 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7699905 d | 14050 | 0.228 | 6.211 | 54 | candidate |
| 6.064363 d | 31490 | 0.368 | 5.84 | 6 | candidate |
| 2.495454 d | 10360 | 1.04 | 5.586 | 18 | candidate |
| 1.751809 d | 8024 | 1.27 | 5.583 | 24 | alias |
| 20.99686 d | 26150 | 1.34 | 5.512 | 2 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1268 b subtracted; 64,559 points over 1459.45 d, white noise 374.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.346184 d | 63.65 | 2.88 | 5.882 | 254 | candidate |
| 30.23088 d | 210.9 | 1.41 | 5.554 | 35 | candidate |
| 21.20195 d | 160.8 | 1.59 | 5.487 | 61 | candidate |
| 16.98054 d | 165.2 | 1.15 | 5.293 | 27 | candidate |
| 4.175386 d | 124 | 0.465 | 5.157 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

