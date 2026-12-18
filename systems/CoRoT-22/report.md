# CoRoT-22

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 323094535 | 1 | 2 min | 11,967 | 2460480 to 2460506 |

## CoRoT-22 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-22 b subtracted; 11,876 points over 26.4056 d, white noise 10460 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.785723 d | 10570 | 1.03 | 6.979 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 2.5σ; another planet's transit or a gap's edge?)) |
| 5.989789 d | 8616 | 0.987 | 6.855 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 6.722735 d | 10210 | 1.02 | 6.736 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?)) |
| 6.550486 d | 9754 | 1.02 | 6.409 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 7.119212 d | 8660 | 1.05 | 6.376 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

