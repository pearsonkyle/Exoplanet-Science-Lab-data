# Kepler-868

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123447451 | 4 | 2 min | 62,812 | 2460313 to 2460559 |
| Kepler | kplr009813499 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-868 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| Kepler | 264 | folded (SNR 20.1) | — | 0.01808 +0.00052 −0.00054 | 88.53 +0.98 −0.83 | 0.286 +0.143 −0.187 | 11.13 +0.42 −0.58 | 3.375 +0.082 −0.102 | 327 +19 −19 | ok, 262 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 288 transits folded at one period: T0 2455695.01553 ± 0.00287, P 5.0325624 ± 0.0000343 d, 309 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-868 b folded, Kepler](figures/Kepler-868_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-868 b subtracted; 62,442 points over 246.346 d, white noise 33390 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.01114 d | 11770 | 1.27 | 6.104 | 10 | candidate |
| 34.1418 d | 13470 | 1.95 | 5.537 | 4 | alias (single event: one transit carries 69% of the SNR²) |
| 3.851001 d | 9011 | 0.766 | 5.37 | 22 | candidate |
| 2.507278 d | 6810 | 0.726 | 5.105 | 36 | alias (odd/even depths differ by 3.5σ; odd/even depths differ by 3.3σ (11074 and 2109 ppm): an eclipsing binary at 5.0146 d?) |
| 18.4258 d | 13650 | 1.24 | 4.995 | 5 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-868 b subtracted; 64,556 points over 1459.45 d, white noise 569.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.30567 d | 341.4 | 1.57 | 6.161 | 40 | candidate |
| 35.82367 d | 232 | 2.96 | 5.531 | 39 | candidate |
| 2.93866 d | 154.2 | 0.546 | 5.351 | 0 |  (0 transits with data) |
| 1.103986 d | 88.6 | 0.573 | 5.119 | 0 |  (0 transits with data) |
| 2.760758 d | 137.8 | 0.581 | 5.081 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

