# Kepler-1550

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121395435 | 3 | 2 min | 50,385 | 2460313 to 2460533 |
| Kepler | kplr003103227 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1550 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.28) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 4 | 23.5 | 0.02543 +0.00098 −0.00093 | 89.88 +0.07 −0.06 | 0.323 +0.137 −0.181 | 151.73 +6.14 −7.65 | 11.037 +0.289 −0.310 | 647 +51 −46 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.28; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.1 yr; T0 2455556.974668 ± 0.006080, P 225.58607562 ± 3.7e-3 d; χ²ᵣ 0.1011, scatter 5.464 min (median error 23.5 min). No flag.

![O − C of Kepler-1550 b](figures/Kepler-1550_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1550 b folded, Kepler](figures/Kepler-1550_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1550 b subtracted; 50,056 points over 220.276 d, white noise 22260 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.36751 d | 23460 | 0.953 | 6.399 | 3 | candidate |
| 12.16446 d | 14230 | 0.732 | 6.088 | 6 | candidate |
| 15.47191 d | 11230 | 1.33 | 5.675 | 5 | candidate |
| 35.15844 d | 14980 | 1.89 | 5.612 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 43.94538 d | 15270 | 2.05 | 5.598 | 2 | candidate (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1550 b subtracted; 64,579 points over 1459.45 d, white noise 362.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.40555 d | 211.5 | 2.31 | 5.545 | 24 | alias |
| 3.626621 d | 103.9 | 0.63 | 5.51 | 0 |  (0 transits with data) |
| 3.295952 d | 87.99 | 0.798 | 5.503 | 0 |  (0 transits with data) |
| 31.42235 d | 182.7 | 1.73 | 5.357 | 41 | candidate |
| 24.63911 d | 160.2 | 1.85 | 5.354 | 50 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

