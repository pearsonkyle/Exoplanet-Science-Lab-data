# Kepler-675

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27006665 | 4 | 2 min | 65,377 | 2460368 to 2460584 |
| Kepler | kplr011918099 | 15 | 29 min, 59 s | 187,756 | 2454965 to 2456424 |

## Kepler-675 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 481 | folded (SNR 67.6) | — | 0.02675 +0.00113 −0.00105 | 87.64 +1.40 −1.08 | 0.367 +0.155 −0.212 | 8.90 +0.34 −0.36 | 1.933 +0.082 −0.138 | 715 +62 −55 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 509 transits folded at one period: T0 2455694.30549 ± 0.0017, P 2.3374313 ± 0.00000944 d, 807 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-675 b folded, Kepler](figures/Kepler-675_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-675 b subtracted; 65,025 points over 216.64 d, white noise 36020 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.35766 d | 18040 | 1.91 | 5.554 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 3.710793 d | 8395 | 0.674 | 5.451 | 27 | candidate |
| 1.732716 d | 6626 | 0.442 | 4.967 | 53 | candidate |
| 3.187638 d | 7708 | 0.615 | 4.962 | 29 | candidate |
| 1.014319 d | 3270 | 0.875 | 4.501 | 90 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-675 b subtracted; 187,276 points over 1459.45 d, white noise 457.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.240675 d | 350.3 | 0.775 | 11.25 | 13 | threshold (one transit deviates (epoch 183, -4.6σ; another planet's transit or a gap's edge?)) |
| 14.48136 d | 444.6 | 0.598 | 8.733 | 7 | alias |
| 21.7221 d | 450.1 | 0.719 | 7.834 | 4 | alias |
| 1.448128 d | 95.15 | 0.906 | 7.322 | 62 | alias |
| 3.62035 d | 144.1 | 0.82 | 6.733 | 25 | alias (odd/even depths differ by 7.8σ (341 and 6 ppm): an eclipsing binary at 7.2407 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

