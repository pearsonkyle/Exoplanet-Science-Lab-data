# Kepler-1358

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158169713 | 5 | 2 min | 83,891 | 2460313 to 2460559 |
| Kepler | kplr007428736 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1358 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 16.4) | — | 0.01246 +0.00065 −0.00061 | 88.56 +0.67 −0.47 | 0.468 +0.124 −0.200 | 18.65 +1.21 −1.14 | 2.595 +0.138 −0.144 | 155 +17 −15 | ok, 103 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455693.03616 ± 0.0021, P 7.0632019 ± 0.0000352 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1358 b folded, Kepler](figures/Kepler-1358_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1358 b subtracted; 83,444 points over 246.342 d, white noise 12730 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.07233 d | 5442 | 1.16 | 6.2 | 9 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 14, 5.1σ; another planet's transit or a gap's edge?)) |
| 14.71777 d | 8495 | 0.724 | 5.881 | 5 | candidate |
| 18.78534 d | 6458 | 0.868 | 5.702 | 7 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 10, 4.9σ; another planet's transit or a gap's edge?)) |
| 7.361748 d | 4428 | 0.811 | 5.594 | 15 | unstable |
| 30.62141 d | 7201 | 1.19 | 5.534 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 6, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1358 b subtracted; 64,535 points over 1459.45 d, white noise 250.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.69531 d | 302.8 | 7.11 | 17.28 | 18 | residue (inconsistent depths: χ²/dof 9.4; secondary eclipse at phase 0.181, 71% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 38.8459 d | 147.5 | 7.52 | 11.73 | 32 | residue (inconsistent depths: χ²/dof 11.2; odd/even depths differ by 12.4σ; odd/even depths differ by 10.3σ (28 and 288 ppm): an eclipsing binary at 77.6918 d?; secondary eclipse at phase 0.362, 80% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 88.29045 d | 222.9 | 6.82 | 10.98 | 14 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 28.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (87 and 306 ppm): an eclipsing binary at 176.5809 d?) |
| 84.80687 d | 177.7 | 8.3 | 10.24 | 17 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 20.7) |
| 70.7237 d | 153.2 | 8.45 | 9.947 | 20 | residue (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 19.9; odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (68 and 234 ppm): an eclipsing binary at 141.4474 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

