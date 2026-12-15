# Kepler-1670

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159375845 | 1 | 2 min | 14,580 | 2460480 to 2460506 |
| Kepler | kplr007522911 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1670 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.11) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 17.4) | — | 0.01968 +0.00062 −0.00071 | 88.19 +0.28 −0.25 | 0.669 +0.053 −0.074 | 21.23 +1.38 −1.21 | 5.669 +0.241 −0.179 | 387 +25 −28 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455702.81886 ± 0.00472, P 20.5000231 ± 0.00023 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1670 b folded, Kepler](figures/Kepler-1670_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1670 b subtracted; 14,466 points over 26.4088 d, white noise 48960 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.707425 d | 21980 | 2.09 | 5.212 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 5.631088 d | 15090 | 4.13 | 4.833 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.901963 d | 13910 | 1.33 | 4.733 | 11 | alias |
| 2.351364 d | 13350 | 1.42 | 4.668 | 10 | candidate |
| 9.518199 d | 26400 | 1.22 | 4.596 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1670 b subtracted; 64,565 points over 1459.45 d, white noise 480.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.42122 d | 254.7 | 2.78 | 5.58 | 24 | candidate |
| 1.262868 d | 100.4 | 0.406 | 5.41 | 0 |  (0 transits with data) |
| 2.360777 d | 107.3 | 0.624 | 5.254 | 0 |  (0 transits with data) |
| 9.154361 d | 195.1 | 0.727 | 5.216 | 0 |  (0 transits with data) |
| 1.792739 d | 110.5 | 0.408 | 5.023 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

