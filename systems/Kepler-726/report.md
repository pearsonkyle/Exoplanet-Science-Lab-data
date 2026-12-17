# Kepler-726

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63000832 | 2 | 2 min | 35,340 | 2460507 to 2460559 |
| Kepler | kplr008689031 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-726 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 50 | 10.2 | 0.03286 +0.00068 −0.00072 | 89.12 +0.11 −0.10 | 0.619 +0.046 −0.056 | 40.19 +1.88 −1.61 | 3.425 +0.074 −0.073 | 1080 +45 −47 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 50 times over 3.8 yr; T0 2455699.437254 ± 0.001140, P 21.80452916 ± 6.3e-5 d; χ²ᵣ 1.394, scatter 12.07 min (median error 10.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -23260 ± 11100 ms/yr (ΔBIC -2.253).

![O − C of Kepler-726 b](figures/Kepler-726_b_oc.svg)

**Velocities:** no velocities.

![Kepler-726 b folded, Kepler](figures/Kepler-726_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-726 b subtracted; 35,166 points over 52.6538 d, white noise 22440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.6641 d | 14980 | 1.01 | 5.532 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 14.29723 d | 14230 | 1.06 | 5.391 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 11.91309 d | 12120 | 1.08 | 5.323 | 4 | candidate (single event: one transit carries 72% of the SNR²) |
| 13.7227 d | 12430 | 1.79 | 5.297 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 17.75125 d | 13260 | 1.14 | 5.206 | 3 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-726 b subtracted; 64,566 points over 1459.45 d, white noise 369 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.366537 d | 99.19 | 0.313 | 5.857 | 0 |  (0 transits with data) |
| 10.37238 d | 175.7 | 0.746 | 5.756 | 0 |  (0 transits with data) |
| 2.311703 d | 100.2 | 0.492 | 5.655 | 0 |  (0 transits with data) |
| 6.462654 d | 108.7 | 1 | 5.305 | 7 | candidate |
| 4.735716 d | 70.14 | 1.73 | 5.2 | 278 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

