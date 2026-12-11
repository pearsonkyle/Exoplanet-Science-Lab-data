# K2-26

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 83181153 | 5 | 2 min | 77,343 | 2459474 to 2460286 |
| K2 | ktwo202083828 | 1 | 29 min | 1,556 | 2456769 to 2456805 |

## K2-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 8.8) | — | 0.04620 +0.00269 −0.00296 | 89.64 +0.25 −0.42 | 0.215 +0.213 −0.147 | 33.13 +2.09 −2.81 | 3.387 +0.204 −0.157 | 2134 +255 −264 | ok, 7 windows |
| K2 | 3 | not recovered (fold SNR 6.23) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 9 transits folded at one period: T0 2459878.19210 ± 0.00396, P 14.5674928 ± 0.000246 d, 2180 ppm in the fold.

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.23; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-26 b folded, TESS](figures/K2-26_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-26 b subtracted; 77,070 points over 811.377 d, white noise 5680 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.990015 d | 1765 | 0.449 | 5.879 | 35 | candidate |
| 18.38095 d | 2148 | 2.03 | 5.625 | 5 | candidate |
| 12.44854 d | 2222 | 0.885 | 5.567 | 10 | candidate |
| 13.70706 d | 2809 | 0.617 | 5.51 | 9 | unstable |
| 9.582053 d | 1106 | 3.84 | 5.465 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-26 b subtracted; 1,516 points over 36.2049 d, white noise 1506 ppm; periods 0.5 to 18.102 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.32486 d | 14160 | 1.87 | 10.89 | 1 |  (1 transit with data) |
| 10.94409 d | 8027 | 2.11 | 10.72 | 3 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 1, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (2474 and 11147 ppm): an eclipsing binary at 21.8882 d?) |
| 11.90253 d | 11940 | 0.91 | 9.947 | 0 |  (0 transits with data) |
| 9.988443 d | 16150 | 1.73 | 9.887 | 1 |  (1 transit with data) |
| 12.89649 d | 4780 | 5.28 | 9.67 | 3 | residue (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 1, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (1964 and 6917 ppm): an eclipsing binary at 25.7930 d?) |

![Periodogram, K2](figures/residual_k2.svg)

