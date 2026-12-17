# Kepler-822

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004466677 | 16 | 29 min, 59 s | 92,577 | 2454965 to 2456415 |

## Kepler-822 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 391 | folded (SNR 25.6) | — | 0.01365 +0.00031 −0.00031 | 89.28 +0.51 −0.74 | 0.108 +0.110 −0.077 | 8.58 +0.26 −0.20 | 2.889 +0.064 −0.091 | 186 +9 −8 | ok, 377 windows |

Kepler: too shallow to time transit by transit; all 418 transits folded at one period: T0 2455691.11789 ± 0.00254, P 3.2229836 ± 0.0000196 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-822 b folded, Kepler](figures/Kepler-822_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-822 b subtracted; 92,269 points over 1450.04 d, white noise 321.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.03647 d | 194.3 | 6.24 | 11.26 | 31 | threshold |
| 84.07081 d | 229.5 | 5.18 | 8.363 | 15 | alias (secondary eclipse at phase 0.500, 82% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 21.01804 d | 95.2 | 6.27 | 7.763 | 61 | alias (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 8.0σ; odd/even depths differ by 7.3σ (14 and 192 ppm): an eclipsing binary at 42.0361 d?) |
| 14.01182 d | 91.78 | 2.93 | 6.312 | 93 | alias |
| 10.50829 d | 59.88 | 4.7 | 5.872 | 118 | alias (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (12 and 106 ppm): an eclipsing binary at 21.0166 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

