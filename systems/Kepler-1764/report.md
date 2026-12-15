# Kepler-1764

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138431522 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr006049190 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1764 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 18 | 11 | 0.03046 +0.00056 −0.00056 | 89.19 +0.09 −0.10 | 0.762 +0.033 −0.043 | 53.67 +3.56 −3.43 | 6.976 +0.130 −0.117 | 928 +35 −34 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.7 yr; T0 2455797.306897 ± 0.002090, P 70.46867169 ± 4.1e-4 d; χ²ᵣ 1.802, scatter 13.02 min (median error 11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 123400 ± 70300 ms/yr (ΔBIC -2.67).

![O − C of Kepler-1764 b](figures/Kepler-1764_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1764 b folded, Kepler](figures/Kepler-1764_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1764 b subtracted; 36,396 points over 52.6538 d, white noise 31130 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.536517 d | 10480 | 1.5 | 5.116 | 6 | candidate |
| 20.19141 d | 14060 | 1.64 | 4.963 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 23.32796 d | 13650 | 1.71 | 4.945 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 5.400584 d | 11150 | 0.856 | 4.898 | 9 | alias |
| 16.71162 d | 17220 | 1.42 | 4.806 | 2 | candidate (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1764 b subtracted; 64,560 points over 1459.45 d, white noise 275.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.598582 d | 158.1 | 0.215 | 6.435 | 0 |  (0 transits with data) |
| 14.27994 d | 135.1 | 1.01 | 5.997 | 2 | candidate |
| 2.269287 d | 63.14 | 0.639 | 5.593 | 0 |  (0 transits with data) |
| 24.33864 d | 110.6 | 2.05 | 5.412 | 55 | candidate |
| 12.12975 d | 105.9 | 1.12 | 5.329 | 32 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

