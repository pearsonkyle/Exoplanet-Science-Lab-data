# Kepler-859

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158317824 | 3 | 2 min | 47,411 | 2460480 to 2460559 |
| Kepler | kplr007512982 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-859 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 42.5) | — | 0.03418 +0.00067 −0.00064 | 89.73 +0.18 −0.21 | 0.200 +0.137 −0.128 | 41.86 +0.89 −1.51 | 3.768 +0.052 −0.058 | 1169 +46 −43 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455688.67627 ± 0.00325, P 20.3817305 ± 0.000157 d, 1260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-859 b folded, Kepler](figures/Kepler-859_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-859 b subtracted; 47,142 points over 79.3177 d, white noise 49560 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.989506 d | 22050 | 0.229 | 6.565 | 31 | candidate |
| 12.55435 d | 32160 | 0.528 | 6.286 | 6 | candidate |
| 2.932543 d | 16110 | 0.421 | 5.565 | 22 | candidate |
| 11.72895 d | 20180 | 0.927 | 5.392 | 6 | candidate |
| 1.466326 d | 10750 | 0.427 | 5.328 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-859 b subtracted; 64,587 points over 1459.45 d, white noise 623.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.004482 d | 167.2 | 2.68 | 8.097 | 196 | threshold |
| 11.04135 d | 250.5 | 1.4 | 6.82 | 89 | candidate |
| 14.00897 d | 191.8 | 2.58 | 6.37 | 97 | alias |
| 3.502373 d | 99.18 | 1.94 | 5.669 | 385 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (163 and 36 ppm): an eclipsing binary at 7.0047 d?) |
| 2.334674 d | 123.7 | 0.782 | 5.533 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

