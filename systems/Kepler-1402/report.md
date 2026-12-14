# Kepler-1402

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26540675 | 4 | 2 min | 67,987 | 2460313 to 2460559 |
| Kepler | kplr011244137 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1402 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 657 | folded (SNR 12.1) | — | 0.00846 +0.00038 −0.00039 | 77.06 +1.42 −1.26 | 0.770 +0.039 −0.051 | 3.43 +0.19 −0.16 | 3.038 +0.152 −0.149 | 72 +7 −6 | ok, 648 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 707 transits folded at one period: T0 2455695.08215 ± 0.00263, P 2.0338818 ± 0.0000127 d, 54.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1402 b folded, Kepler](figures/Kepler-1402_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1402 b subtracted; 67,618 points over 246.343 d, white noise 16520 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.61. Listed: 54.05956 d (30800 ppm, SNR 11.07, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.2472 d | 32020 | 0.613 | 11.16 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 54.05956 d | 30800 | 0.656 | 11.07 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 12.01289 d | 12220 | 0.633 | 7.98 | 8 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 9.7; odd/even depths differ by 6.9σ; odd/even depths differ by 6.8σ (26429 and 4807 ppm): an eclipsing binary at 24.0258 d?) |
| 24.09048 d | 12780 | 0.911 | 7.364 | 4 | candidate |
| 13.63203 d | 9261 | 2.3 | 7.275 | 4 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 1, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1402 b subtracted; 64,597 points over 1459.45 d, white noise 252.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.1382 d | 103 | 1.56 | 5.661 | 75 | candidate |
| 15.24704 d | 93.04 | 1.6 | 5.569 | 87 | candidate |
| 1.756554 d | 34.93 | 0.92 | 4.626 | 0 |  (0 transits with data) |
| 0.6854587 d | 30.4 | 0.449 | 4.51 | 0 |  (0 transits with data) |
| 0.728749 d | 29.63 | 0.499 | 4.478 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

