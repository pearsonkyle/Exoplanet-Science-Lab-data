# Kepler-1237

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008570333 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1237 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 18 | folded (SNR 13.9) | — | 0.02639 +0.00104 −0.00111 | 89.56 +0.09 −0.09 | 0.693 +0.065 −0.094 | 89.68 +9.09 −8.29 | 5.463 +0.160 −0.137 | 696 +56 −57 | ok, 17 windows |

Kepler: too shallow to time transit by transit; all 18 transits folded at one period: T0 2455659.73587 ± 0.00467, P 84.5737797 ± 0.000937 d, 583 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1237 b folded, Kepler](figures/Kepler-1237_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1237 b subtracted; 64,573 points over 1459.45 d, white noise 517.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.10984 d | 312.1 | 1.04 | 5.859 | 7 | candidate |
| 52.72705 d | 303.1 | 2.46 | 5.852 | 24 | candidate |
| 80.09274 d | 384 | 2.29 | 5.756 | 16 | unstable |
| 58.88063 d | 402 | 1.76 | 5.693 | 20 | candidate |
| 8.278388 d | 150.7 | 1.33 | 5.41 | 114 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

