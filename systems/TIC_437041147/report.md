# TIC 437041147

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437041147 | 8 | 10 min, 3 min | 43,701 | 2459229 to 2461063 |

## TIC 437041147 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 5.85) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.85; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 437041147 b subtracted; 43,459 points over 1833.88 d, white noise 1271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 369. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.03146 d | 451200 | 0.816 | 903 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 663.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 925.8σ; odd/even depths differ by 933.9σ (1175 and 926121 ppm): an eclipsing binary at 162.0629 d?) |
| 93.4952 d | 451500 | 0.792 | 899.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 664.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 927.0σ; odd/even depths differ by 953.3σ (931116 and -40 ppm): an eclipsing binary at 186.9904 d?) |
| 99.74756 d | 426100 | 0.809 | 877.3 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 698.4σ; another planet's transit or a gap's edge?)) |
| 59.84854 d | 426100 | 0.809 | 877.3 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 698.4σ; another planet's transit or a gap's edge?)) |
| 79.79852 d | 425500 | 0.808 | 876 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 699.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 951.1σ; odd/even depths differ by 976.9σ (1659 and 927747 ppm): an eclipsing binary at 159.5970 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

