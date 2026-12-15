# Kepler-1589

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377909767 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005371777 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1589 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 1085 | folded (SNR 9.83) | — | 0.00740 +0.00046 −0.00040 | 85.72 +2.93 −4.01 | 0.239 +0.207 −0.161 | 3.16 +0.19 −0.17 | 2.347 +0.155 −0.168 | 55 +7 −6 | ok, 844 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1154 transits folded at one period: T0 2455694.39604 ± 0.00216, P 0.9916600 ± 0.00000508 d, 56 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1589 b folded, Kepler](figures/Kepler-1589_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1589 b subtracted; 36,395 points over 52.6538 d, white noise 37860 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.203575 d | 16610 | 1.52 | 6.561 | 7 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 4, 5.7σ; another planet's transit or a gap's edge?)) |
| 7.646725 d | 17400 | 1.37 | 6.493 | 7 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 4, 6.4σ; another planet's transit or a gap's edge?)) |
| 9.774076 d | 22080 | 1.15 | 6.34 | 5 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 3, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (38958 and 11213 ppm): an eclipsing binary at 19.5482 d?) |
| 6.976749 d | 24130 | 0.815 | 6.181 | 6 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 4, 6.0σ; another planet's transit or a gap's edge?)) |
| 10.58241 d | 20350 | 1.28 | 6.164 | 5 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (38501 and 8839 ppm): an eclipsing binary at 21.1648 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1589 b subtracted; 51,638 points over 1459.45 d, white noise 336.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.253246 d | 88.57 | 0.6 | 5.619 | 0 |  (0 transits with data) |
| 5.093619 d | 96.95 | 1.09 | 5.44 | 44 | candidate |
| 0.5567407 d | 38.46 | 0.495 | 4.444 | 0 |  (0 transits with data) |
| 0.6379106 d | 44.37 | 0.402 | 4.334 | 0 |  (0 transits with data) |
| 0.7510803 d | 38.43 | 0.61 | 4.25 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

