# Kepler-364

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123358019 | 10 | 30 min, 10 min, 2 min | 82,703 | 2458683 to 2460559 |
| Kepler | kplr010253547 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-364 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 12.9) | — | 0.00988 +0.00039 −0.00038 | 89.67 +0.22 −0.29 | 0.163 +0.137 −0.110 | 28.51 +0.75 −0.81 | 6.835 +0.158 −0.187 | 98 +8 −7 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455689.82761 ± 0.00606, P 25.7460241 ± 0.00037 d, 91.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-364 b folded, Kepler](figures/Kepler-364_b_kepler_fold.svg)

## Kepler-364 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 18.1) | — | 0.01507 +0.00047 −0.00045 | 89.25 +0.07 −0.07 | 0.666 +0.043 −0.045 | 51.08 +1.81 −2.00 | 6.899 +0.192 −0.293 | 227 +14 −13 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 24 transits folded at one period: T0 2455668.94242 ± 0.00585, P 59.9808443 ± 0.000833 d, 199 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-364 c folded, Kepler](figures/Kepler-364_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-364 b, Kepler-364 c subtracted; 82,225 points over 1875.84 d, white noise 5685 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.97014 d | 6343 | 3.5 | 6.539 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 64.52964 d | 2379 | 8.16 | 6.361 | 3 | unstable |
| 69.49264 d | 3219 | 3.8 | 5.929 | 3 | candidate |
| 74.76747 d | 4190 | 2.5 | 5.92 | 3 | candidate |
| 76.94634 d | 2292 | 6.9 | 5.92 | 3 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-364 b, Kepler-364 c subtracted; 64,564 points over 1459.45 d, white noise 171.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.1042 d | 114.2 | 2.16 | 6.139 | 24 | unstable |
| 8.904836 d | 37.19 | 2.78 | 5.619 | 150 | candidate |
| 6.7063 d | 41.79 | 1.56 | 5.44 | 194 | candidate |
| 18.23476 d | 63.8 | 1.63 | 5.293 | 75 | candidate |
| 7.401429 d | 41.57 | 1.46 | 5.015 | 175 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

