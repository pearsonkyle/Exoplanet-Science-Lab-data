# Kepler-979

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239285770 | 4 | 2 min | 70,405 | 2460313 to 2460559 |
| Kepler | kplr009735426 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-979 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 46.1) | — | 0.03179 +0.00059 −0.00057 | 87.74 +0.14 −0.14 | 0.822 +0.018 −0.020 | 20.84 +0.83 −0.82 | 1.849 +0.046 −0.043 | 1011 +38 −36 | ok, 166 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455691.56701 ± 0.0015, P 8.0880094 ± 0.0000289 d, 857 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-979 b folded, Kepler](figures/Kepler-979_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-979 b subtracted; 70,059 points over 246.344 d, white noise 19770 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.692041 d | 3569 | 0.604 | 5.361 | 59 | candidate |
| 1.88523 d | 5420 | 0.268 | 5.267 | 55 | candidate |
| 1.066714 d | 1410 | 2.16 | 5.074 | 93 | candidate |
| 4.448895 d | 4725 | 0.767 | 4.988 | 23 | candidate |
| 0.8022212 d | 2472 | 0.517 | 4.973 | 122 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-979 b subtracted; 64,587 points over 1459.45 d, white noise 368 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.84821 d | 317 | 1.64 | 7.18 | 29 | threshold |
| 58.62984 d | 342.8 | 1.71 | 6.874 | 20 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 24, 8.2σ; another planet's transit or a gap's edge?)) |
| 17.46623 d | 123 | 2.97 | 6.126 | 77 | candidate |
| 6.488031 d | 127.8 | 0.799 | 5.238 | 0 |  (0 transits with data) |
| 5.152056 d | 99.1 | 0.955 | 5.079 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

