# Kepler-1301

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158278132 | 2 | 2 min | 29,906 | 2460480 to 2460533 |
| Kepler | kplr006933567 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1301 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 12.7) | — | 0.01719 +0.00085 −0.00085 | 87.84 +0.17 −0.17 | 0.791 +0.034 −0.038 | 20.96 +0.99 −0.88 | 2.119 +0.117 −0.120 | 295 +30 −28 | ok, 148 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455690.15616 ± 0.00193, P 9.0823942 ± 0.0000417 d, 219 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1301 b folded, Kepler](figures/Kepler-1301_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1301 b subtracted; 29,716 points over 53.2488 d, white noise 27100 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.44. Listed: 13.29966 d (20550 ppm, SNR 8.798, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.29966 d | 20550 | 2.89 | 8.798 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 12.67469 d | 14480 | 2.99 | 7.423 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?)) |
| 23.59016 d | 11950 | 3.78 | 6.613 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (24746 and 6406 ppm): an eclipsing binary at 47.1803 d?) |
| 6.783428 d | 9140 | 2.52 | 6.411 | 7 | alias (one transit deviates (epoch 1, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.0σ (16044 and 4531 ppm): an eclipsing binary at 13.5669 d?) |
| 2.789683 d | 13340 | 0.505 | 6.055 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1301 b subtracted; 64,555 points over 1459.45 d, white noise 392.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.082557 d | 168.3 | 2.07 | 9.493 | 150 | residue |
| 27.24674 d | 209.3 | 2.17 | 7.139 | 52 | residue |
| 18.16487 d | 169.4 | 2.22 | 7.136 | 78 | residue |
| 4.541199 d | 92.5 | 1.86 | 6.972 | 293 | residue (odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (8 and 178 ppm): an eclipsing binary at 9.0824 d?) |
| 13.62352 d | 138.4 | 2.02 | 6.351 | 102 | residue (odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (59 and 215 ppm): an eclipsing binary at 27.2470 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

