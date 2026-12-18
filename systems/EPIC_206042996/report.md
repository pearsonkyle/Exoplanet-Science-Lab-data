# EPIC 206042996

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12785571 | 2 | 2 min | 25,809 | 2459448 to 2460829 |
| K2 | ktwo206042996 | 1 | 29 min | 3,103 | 2456977 to 2457046 |

## EPIC 206042996 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 10.4) | — | 0.03524 +0.00189 −0.00196 | 89.30 +0.46 −0.69 | 0.196 +0.187 −0.129 | 16.04 +0.78 −0.68 | 2.529 +0.133 −0.134 | 1242 +137 −135 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 13 transits folded at one period: T0 2457010.25083 ± 0.00199, P 5.3022110 ± 0.000529 d, 1340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![EPIC 206042996 b folded, K2](figures/EPIC_206042996_b_k2_fold.svg)

## EPIC 206042996 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 100 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| K2 | 183 | not recovered (fold SNR 12.9) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 12.9; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 206042996 b, EPIC 206042996 c subtracted; 25,693 points over 1380.82 d, white noise 35580 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.44953 d | 20790 | 0.628 | 5.86 | 7 | candidate (single event: one transit carries 53% of the SNR²) |
| 0.5588486 d | 10320 | 0.268 | 5.81 | 65 | candidate |
| 0.6475443 d | 12460 | 0.22 | 5.78 | 54 | alias |
| 5.093796 d | 21540 | 0.559 | 5.763 | 7 | alias (single event: one transit carries 56% of the SNR²) |
| 2.506195 d | 15550 | 0.499 | 5.743 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 206042996 b, EPIC 206042996 c subtracted; 3,043 points over 69.0797 d, white noise 679 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.85258 d | 3842 | 0.953 | 11.15 | 0 |  (0 transits with data) |
| 9.21174 d | 2420 | 0.906 | 11 | 0 | residue (0 transits with data) |
| 18.41839 d | 2739 | 1.3 | 10.87 | 3 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 9.5σ (309 and 5245 ppm): an eclipsing binary at 36.8368 d?) |
| 13.81388 d | 2453 | 1.29 | 10.11 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 6.9σ (693 and 4061 ppm): an eclipsing binary at 27.6278 d?) |
| 12.27306 d | 2120 | 1.27 | 9.694 | 2 | residue (single event: one transit carries 55% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

