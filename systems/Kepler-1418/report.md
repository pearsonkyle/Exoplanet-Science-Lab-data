# Kepler-1418

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258202336 | 3 | 2 min | 48,949 | 2460313 to 2460533 |
| Kepler | kplr006263593 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1418 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 10.4) | — | 0.01820 +0.00115 −0.00103 | 89.29 +0.22 −0.16 | 0.535 +0.105 −0.156 | 43.11 +1.77 −1.84 | 3.468 +0.231 −0.271 | 331 +43 −36 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455666.59859 ± 0.00356, P 22.4767777 ± 0.000194 d, 310 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1418 b folded, Kepler](figures/Kepler-1418_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1418 b subtracted; 48,609 points over 220.278 d, white noise 17510 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.94565 d | 10960 | 0.747 | 6.102 | 6 | alias (single event: one transit carries 53% of the SNR²) |
| 14.71443 d | 14290 | 0.612 | 6.085 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 4.211155 d | 5355 | 0.952 | 5.808 | 16 | candidate |
| 17.79251 d | 15640 | 0.43 | 5.768 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 1.583773 d | 5703 | 0.304 | 5.765 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1418 b subtracted; 49,998 points over 1426.41 d, white noise 468.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.71297 d | 236.3 | 4.1 | 6.402 | 24 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 19, 6.5σ; another planet's transit or a gap's edge?)) |
| 90.09269 d | 342.6 | 3.48 | 6.357 | 13 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 10, 5.5σ; another planet's transit or a gap's edge?)) |
| 67.63375 d | 302.8 | 3.58 | 5.908 | 15 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 13, 5.9σ; another planet's transit or a gap's edge?)) |
| 99.57261 d | 372.1 | 3.19 | 5.863 | 11 | candidate (one transit deviates (epoch 11, 4.4σ; another planet's transit or a gap's edge?)) |
| 72.33944 d | 256 | 4.3 | 5.82 | 16 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 12, 6.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

