# Kepler-627

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137413972 | 4 | 2 min | 72,983 | 2460313 to 2460559 |
| Kepler | kplr004656049 | 17 | 29 min, 59 s | 91,079 | 2454965 to 2456424 |

## Kepler-627 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 30 | 18.7 | 0.01954 +0.00042 −0.00042 | 89.41 +0.25 −0.19 | 0.438 +0.108 −0.166 | 42.30 +2.71 −2.80 | 6.767 +0.133 −0.113 | 382 +16 −16 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.9 yr; T0 2455656.759841 ± 0.002440, P 40.69902955 ± 2.1e-4 d; χ²ᵣ 1.508, scatter 20.77 min (median error 18.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -60040 ± 36700 ms/yr (ΔBIC -0.6276).

![O − C of Kepler-627 b](figures/Kepler-627_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-627 b folded, Kepler](figures/Kepler-627_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-627 b subtracted; 72,593 points over 246.343 d, white noise 12410 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.67151 d | 9498 | 3.08 | 7.966 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 44.75363 d | 9498 | 3.08 | 7.966 | 2 | unstable (single event: one transit carries 77% of the SNR²) |
| 25.11887 d | 7247 | 2.76 | 7.928 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 64.08168 d | 8592 | 3.66 | 7.667 | 2 | alias (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.1σ) |
| 48.06338 d | 8567 | 3.66 | 7.621 | 2 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-627 b subtracted; 90,766 points over 1459.45 d, white noise 213.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.26873 d | 62.27 | 2.89 | 5.505 | 68 | alias |
| 19.18333 d | 72.19 | 2.04 | 5.412 | 70 | alias |
| 10.76586 d | 54.95 | 1.9 | 5.252 | 122 | alias |
| 19.4766 d | 72.79 | 1.89 | 5.135 | 66 | alias |
| 1.499663 d | 23.49 | 1.33 | 5.016 | 601 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

