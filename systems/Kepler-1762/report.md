# Kepler-1762

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004650733 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1762 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 43 | folded (SNR 15.3) | — | 0.01971 +0.00064 −0.00071 | 88.87 +0.14 −0.17 | 0.741 +0.047 −0.051 | 37.39 +2.62 −2.94 | 4.233 +0.138 −0.109 | 389 +26 −27 | ok, 43 windows |

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455685.85505 ± 0.00359, P 29.5389948 ± 0.000252 d, 314 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1762 b folded, Kepler](figures/Kepler-1762_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1762 b subtracted; 64,544 points over 1459.45 d, white noise 346.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.19579 d | 142 | 2.37 | 5.659 | 49 | unstable |
| 64.30227 d | 238.2 | 2.02 | 5.563 | 20 | candidate |
| 22.19586 d | 100.3 | 3.15 | 5.094 | 61 | alias |
| 18.42079 d | 92.01 | 2.96 | 4.926 | 72 | candidate |
| 20.28799 d | 118.3 | 1.96 | 4.912 | 65 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

