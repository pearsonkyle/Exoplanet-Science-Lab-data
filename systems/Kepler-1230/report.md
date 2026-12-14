# Kepler-1230

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237157859 | 3 | 2 min | 48,883 | 2460313 to 2460533 |
| Kepler | kplr006343170 | 7 | 29 min | 25,547 | 2454965 to 2456391 |

## Kepler-1230 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | folded (SNR 14.9) | — | 0.02364 +0.00136 −0.00147 | 87.83 +0.82 −0.63 | 0.717 +0.091 −0.204 | 18.91 +3.27 −2.55 | 2.923 +0.293 −0.178 | 559 +66 −67 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455676.51073 ± 0.00235, P 9.9566342 ± 0.0000569 d, 502 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1230 b folded, Kepler](figures/Kepler-1230_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1230 b subtracted; 48,545 points over 220.278 d, white noise 28160 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.42378 d | 13480 | 1.96 | 6.36 | 4 | candidate |
| 12.93286 d | 16840 | 0.847 | 6.312 | 6 | candidate |
| 8.130706 d | 12850 | 1.14 | 6.037 | 7 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.235101 d | 3120 | 2.26 | 5.771 | 56 | candidate |
| 0.7533386 d | 2515 | 2.1 | 5.706 | 92 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1230 b subtracted; 25,467 points over 1426.41 d, white noise 498.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.55535 d | 168.7 | 0.56 | 5.74 | 0 |  (0 transits with data) |
| 1.682835 d | 150.6 | 0.742 | 5.639 | 0 |  (0 transits with data) |
| 3.549777 d | 169.8 | 1.16 | 5.5 | 50 | candidate |
| 3.365089 d | 173 | 1.04 | 5.417 | 18 | candidate |
| 1.774889 d | 115.2 | 1.17 | 5.301 | 108 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

