# Kepler-158

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120103325 | 7 | 2 min | 124,058 | 2459391 to 2460533 |
| Kepler | kplr004633570 | 25 | 29 min, 59 s | 844,727 | 2454965 to 2456391 |

## Kepler-158 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 31.4) | — | 0.02837 +0.00059 −0.00062 | 88.87 +0.08 −0.07 | 0.720 +0.025 −0.031 | 36.46 +1.22 −1.14 | 2.573 +0.049 −0.051 | 805 +34 −35 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455676.12264 ± 0.00218, P 16.7091972 ± 0.0000884 d, 656 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-158 b folded, Kepler](figures/Kepler-158_b_kepler_fold.svg)

## Kepler-158 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 1.47) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 25.8) | — | 0.02365 +0.00071 −0.00062 | 89.58 +0.14 −0.10 | 0.390 +0.075 −0.125 | 52.67 +1.89 −1.73 | 3.925 +0.083 −0.086 | 559 +34 −29 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455675.16273 ± 0.0034, P 28.5514109 ± 0.000236 d, 564 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-158 c folded, Kepler](figures/Kepler-158_c_kepler_fold.svg)

## Kepler-158 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 269 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 1330 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-158 b, Kepler-158 c, Kepler-158 d subtracted; 123,545 points over 1142.48 d, white noise 13410 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75575 d | 13470 | 1.9 | 7.595 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 98.55381 d | 12740 | 2.71 | 7.566 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 80.33794 d | 6323 | 3.75 | 7.194 | 3 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.2σ (12185 and 5024 ppm): an eclipsing binary at 160.6759 d?) |
| 82.64597 d | 13790 | 0.753 | 6.98 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.91847 d | 8581 | 2.11 | 6.843 | 2 | alias (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-158 b, Kepler-158 c, Kepler-158 d subtracted; 842,664 points over 1426.42 d, white noise 1363 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.91179 d | 636.9 | 1.5 | 10.08 | 11 | candidate (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 22.1; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (336 and 893 ppm): an eclipsing binary at 133.8236 d?) |
| 85.20142 d | 492.6 | 2.08 | 9.849 | 12 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 17.0; odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (781 and 304 ppm): an eclipsing binary at 170.4028 d?) |
| 81.18618 d | 623.1 | 1.2 | 8.556 | 9 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 8.0σ (1443 and 219 ppm): an eclipsing binary at 162.3724 d?) |
| 98.74349 d | 655.7 | 1.28 | 8.398 | 5 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 6.2σ (1196 and 223 ppm): an eclipsing binary at 197.4870 d?) |
| 44.73636 d | 403.9 | 1.08 | 7.711 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 21, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.1σ (615 and 182 ppm): an eclipsing binary at 89.4727 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

