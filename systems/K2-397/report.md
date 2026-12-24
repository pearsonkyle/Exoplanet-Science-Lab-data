# K2-397

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6139066 | 4 | 2 min | 63,111 | 2459474 to 2460259 |
| K2 | ktwo247383003 | 1 | 29 min | 3,352 | 2457822 to 2457901 |

## K2-397 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 5.13) | — | — | — | — | — | — | — | not run |
| K2 | 21 | folded (SNR 14.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.13; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457862.87153 ± 0.000858, P 3.5721359 ± 0.000133 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-397 b subtracted; 62,895 points over 785.255 d, white noise 2152 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.70971 d | 3637 | 2.12 | 11.45 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.1σ (4798 and 2277 ppm): an eclipsing binary at 111.4194 d?) |
| 48.28075 d | 3720 | 2.49 | 11.37 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.1σ (4878 and 2307 ppm): an eclipsing binary at 96.5615 d?) |
| 42.60053 d | 3760 | 2.52 | 11.36 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (4884 and 2308 ppm): an eclipsing binary at 85.2011 d?) |
| 51.72922 d | 3745 | 2.52 | 11.33 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 45.26306 d | 3745 | 2.52 | 11.33 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-397 b subtracted; 3,237 points over 79.5411 d, white noise 102.1 ppm; periods 0.5 to 39.771 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.89649 d | 1333 | 2.79 | 17.86 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 29.6626 d | 1260 | 3.33 | 17.39 | 2 | candidate (single event: one transit carries 70% of the SNR²; odd/even transits offset by -61.9 min (10.3σ): an eccentric eclipsing binary at 59.3252 d?; secondary eclipse at phase 0.012, 42% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 14.43509 d | 1134 | 0.978 | 15.66 | 0 |  (0 transits with data) |
| 14.82154 d | 603.6 | 2.54 | 12.23 | 5 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 42.1; odd/even depths differ by 12.6σ; odd/even depths differ by 12.2σ (1404 and 145 ppm): an eclipsing binary at 29.6431 d?) |
| 1.111302 d | 136 | 2.85 | 10.68 | 67 | candidate (inconsistent depths: χ²/dof 10.9) |

![Periodogram, K2](figures/residual_k2.svg)
