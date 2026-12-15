# Kepler-1593

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008459663 | 16 | 29 min | 63,175 | 2455003 to 2456424 |

## Kepler-1593 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | folded (SNR 9.08) | — | 0.03024 +0.00197 −0.00214 | 89.82 +0.05 −0.03 | 0.583 +0.084 −0.161 | 184.38 +8.69 −8.13 | 6.128 +0.570 −0.366 | 914 +123 −125 | ok, 7 windows |

Kepler: too shallow to time transit by transit; all 8 transits folded at one period: T0 2455732.49498 ± 0.00662, P 174.5084504 ± 0.00282 d, 899 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1593 b folded, Kepler](figures/Kepler-1593_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1593 b subtracted; 62,968 points over 1421.19 d, white noise 832.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.70654 d | 483 | 2.26 | 6.184 | 30 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 25, 6.2σ; another planet's transit or a gap's edge?)) |
| 61.96672 d | 543.2 | 2.55 | 6.143 | 21 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 17, 5.5σ; another planet's transit or a gap's edge?)) |
| 39.47333 d | 528.4 | 1.57 | 6.04 | 34 | candidate |
| 25.19313 d | 311.6 | 2.93 | 5.957 | 53 | candidate (one transit deviates (epoch 43, 7.3σ; another planet's transit or a gap's edge?)) |
| 40.34129 d | 419 | 2.57 | 5.838 | 32 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

