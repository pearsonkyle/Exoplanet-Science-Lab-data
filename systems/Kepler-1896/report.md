# Kepler-1896

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394175334 | 2 | 2 min | 33,719 | 2460480 to 2460533 |
| Kepler | kplr005092266 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1896 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 12.7) | — | 0.02491 +0.00122 −0.00104 | 89.05 +0.10 −0.10 | 0.820 +0.030 −0.035 | 49.40 +3.70 −3.33 | 4.254 +0.169 −0.129 | 620 +62 −51 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455826.64134 ± 0.00313, P 44.8702364 ± 0.000392 d, 501 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1896 b folded, Kepler](figures/Kepler-1896_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1896 b subtracted; 33,512 points over 53.249 d, white noise 53070 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.33843 d | 35130 | 2.69 | 7.34 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 21.7953 d | 25480 | 3.58 | 7.112 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (5797 and 35679 ppm): an eclipsing binary at 43.5906 d?) |
| 22.95014 d | 21590 | 4.33 | 6.891 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 18.46778 d | 37950 | 1.69 | 6.78 | 3 | alias (single event: one transit carries 85% of the SNR²) |
| 14.51211 d | 17410 | 6.04 | 6.757 | 4 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 3, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1896 b subtracted; 54,775 points over 1238.54 d, white noise 482.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.673047 d | 167.7 | 0.629 | 6.058 | 0 |  (0 transits with data) |
| 1.076897 d | 99.45 | 0.456 | 5.769 | 0 |  (0 transits with data) |
| 1.906708 d | 105.2 | 0.732 | 5.763 | 0 |  (0 transits with data) |
| 4.725739 d | 194.1 | 0.522 | 5.708 | 0 |  (0 transits with data) |
| 26.41541 d | 237.8 | 1.91 | 5.46 | 39 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

