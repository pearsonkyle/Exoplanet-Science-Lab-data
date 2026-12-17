# Kepler-1969

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27240575 | 4 | 2 min | 68,855 | 2460368 to 2460584 |
| Kepler | kplr011513486 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-1969 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 196 | folded (SNR 11.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 213 transits folded at one period: T0 2455714.65745 ± 0.00158, P 6.6475746 ± 0.0000256 d, 263 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1969 b subtracted; 68,519 points over 216.64 d, white noise 63030 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 3.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.08574 d | 97350 | 0.509 | 7.214 | 3 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 6, 5.3σ; another planet's transit or a gap's edge?)) |
| 19.01605 d | 48580 | 0.909 | 7.012 | 6 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?)) |
| 20.65037 d | 49760 | 1.03 | 6.182 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 5.2σ; another planet's transit or a gap's edge?)) |
| 12.72384 d | 41600 | 1.03 | 6.159 | 6 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 13, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (65501 and 19828 ppm): an eclipsing binary at 25.4477 d?) |
| 13.5516 d | 46250 | 0.957 | 6.15 | 5 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 12, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (13439 and 70555 ppm): an eclipsing binary at 27.1032 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1969 b subtracted; 62,958 points over 1421.2 d, white noise 540.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.70231 d | 231.1 | 3.46 | 6.147 | 37 | candidate |
| 3.720491 d | 257.8 | 0.238 | 5.63 | 0 |  (0 transits with data) |
| 4.839388 d | 149.5 | 0.88 | 5.442 | 0 |  (0 transits with data) |
| 4.524555 d | 177 | 0.603 | 5.432 | 0 |  (0 transits with data) |
| 3.632543 d | 101.2 | 1.36 | 5.269 | 260 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

