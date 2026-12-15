# Kepler-1699

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26584080 | 4 | 2 min | 67,640 | 2460313 to 2460559 |
| Kepler | kplr011244682 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1699 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 15.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 413 transits folded at one period: T0 2455695.67728 ± 0.00101, P 3.4907732 ± 0.00000835 d, 273 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1699 b subtracted; 67,269 points over 246.343 d, white noise 15230 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.59. Listed: 43.32214 d (16280 ppm, SNR 10.05, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.33318 d | 16950 | 1.76 | 10.19 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (9055 and 25852 ppm): an eclipsing binary at 132.6664 d?) |
| 43.32214 d | 16280 | 1.76 | 10.05 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (8482 and 25852 ppm): an eclipsing binary at 86.6443 d?) |
| 49.75173 d | 14050 | 1.47 | 9.25 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.9σ (5260 and 18404 ppm): an eclipsing binary at 99.5035 d?) |
| 15.78042 d | 9610 | 1.64 | 7.6 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 42.84322 d | 9052 | 2.27 | 7.104 | 3 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 36.4; odd/even depths differ by 7.4σ; odd/even depths differ by 8.2σ (1885 and 25361 ppm): an eclipsing binary at 85.6864 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1699 b subtracted; 64,498 points over 1459.43 d, white noise 263 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.93713 d | 577.4 | 6.99 | 17.13 | 62 | residue (inconsistent depths: χ²/dof 7.2; secondary eclipse at phase 0.322, 77% of the transit's depth (SNR 13.3): a companion that bright is a star (eclipsing binary)) |
| 4.204729 d | 153.9 | 17.3 | 15.68 | 330 | threshold (inconsistent depths: χ²/dof 3.7) |
| 41.90638 d | 623.4 | 6.73 | 13.07 | 32 | alias (inconsistent depths: χ²/dof 7.8; secondary eclipse at phase 0.501, 71% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 0.7225441 d | 81.4 | 6.34 | 12.96 | 1864 | threshold (inconsistent depths: χ²/dof 2.4) |
| 0.598638 d | 71.84 | 6.25 | 12.52 | 2244 | threshold (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

