# Kepler-834

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158392088 | 3 | 2 min | 46,270 | 2460480 to 2460559 |
| Kepler | kplr008874090 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-834 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 20.5) | — | 0.02369 +0.00072 −0.00066 | 89.64 +0.24 −0.27 | 0.199 +0.134 −0.133 | 31.33 +0.84 −0.91 | 3.246 +0.067 −0.075 | 561 +35 −31 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455687.73586 ± 0.00277, P 13.3238915 ± 0.0000877 d, 571 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-834 b folded, Kepler](figures/Kepler-834_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-834 b subtracted; 46,015 points over 79.3178 d, white noise 40490 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.12675 d | 5426 | 1.66 | 6.592 | 57 | alias (one transit deviates (epoch 69, 3.3σ; another planet's transit or a gap's edge?)) |
| 0.7507269 d | 4512 | 1.34 | 6.048 | 86 | candidate |
| 0.6257047 d | 4619 | 0.99 | 5.773 | 104 | candidate |
| 11.25217 d | 22390 | 0.857 | 5.773 | 5 | candidate |
| 2.877397 d | 8764 | 1.28 | 5.723 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-834 b subtracted; 64,582 points over 1459.45 d, white noise 622.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.9061 d | 261.7 | 3.6 | 8.323 | 70 | threshold |
| 37.81198 d | 333.3 | 3.57 | 7.27 | 33 | alias |
| 9.453051 d | 155.1 | 3.8 | 7.174 | 141 | alias (odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (58 and 257 ppm): an eclipsing binary at 18.9061 d?) |
| 6.892278 d | 250 | 0.697 | 5.795 | 0 |  (0 transits with data) |
| 8.855122 d | 263.2 | 0.76 | 5.652 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

