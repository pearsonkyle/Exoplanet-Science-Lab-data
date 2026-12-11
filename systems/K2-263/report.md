# K2-263

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21276520 | 5 | 2 min, 3 min | 64,105 | 2459500 to 2461062 |
| K2 | ktwo211682544 | 3 | 29 min, 59 s | 189,534 | 2457140 to 2458302 |

## K2-263 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| K2 | 5 | folded (SNR 23.7) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2457704.57845 ± 0.00273, P 50.8188519 ± 0.000414 d, 439 ppm in the fold.

K2: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

K2 fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-263 b folded, K2](figures/K2-263_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-263 b subtracted; 63,866 points over 1561.84 d, white noise 1668 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 59.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.67575 d | 20640 | 7.41 | 90.24 | 1 |  (1 transit with data) |
| 58.4568 d | 20200 | 6.09 | 90.06 | 1 | untested (1 transit with data) |
| 54.28131 d | 20200 | 6.09 | 90.06 | 1 | unstable (1 transit with data) |
| 47.49615 d | 20200 | 6.09 | 90.06 | 1 | unstable (1 transit with data) |
| 44.70226 d | 20200 | 6.09 | 90.06 | 1 | unstable (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-263 b subtracted; 188,961 points over 1162.73 d, white noise 257.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.2. Listed: 94.82491 d (3446 ppm, SNR 99.94, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.89436 d | 3454 | 1.86 | 101.1 | 1 | alias (1 transit with data; odd/even depths differ by 36.7σ (47 and 3456 ppm): an eclipsing binary at 195.7887 d?) |
| 94.82491 d | 3446 | 1.84 | 99.94 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 47.3σ (85 and 3461 ppm): an eclipsing binary at 189.6498 d?) |
| 68.62778 d | 3533 | 1.63 | 99.05 | 1 | alias (1 transit with data; odd/even depths differ by 43.9σ (89 and 3533 ppm): an eclipsing binary at 137.2556 d?) |
| 67.71375 d | 2802 | 1.64 | 89.02 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -38.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.9σ; odd/even depths differ by 53.9σ (3541 and 213 ppm): an eclipsing binary at 135.4275 d?) |
| 69.92576 d | 2564 | 1.66 | 87.43 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, -40.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.6σ; odd/even depths differ by 47.0σ (525 and 3533 ppm): an eclipsing binary at 139.8515 d?; odd/even transits offset by -8.8 min (3.9σ): an eccentric eclipsing binary at 139.8515 d?) |

![Periodogram, K2](figures/residual_k2.svg)

