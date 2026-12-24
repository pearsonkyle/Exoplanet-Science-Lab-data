# Kepler-1878

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184998205 | 1 | 2 min | 17,064 | 2460507 to 2460533 |
| Kepler | kplr008263545 | 14 | 29 min | 54,971 | 2455185 to 2456424 |

## Kepler-1878 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 253 | folded (SNR 17.4) | — | 0.02086 +0.00079 −0.00077 | 85.12 +0.50 −0.56 | 0.784 +0.038 −0.040 | 9.21 +0.58 −0.63 | 2.426 +0.093 −0.100 | 435 +33 −31 | ok, 252 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 276 transits folded at one period: T0 2455805.01881 ± 0.00212, P 4.4458895 ± 0.0000263 d, 337 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1878 b folded, Kepler](figures/Kepler-1878_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1878 b subtracted; 16,978 points over 26.585 d, white noise 44110 ppm; periods 0.5 to 13.293 d; the periodogram's noise floor is SNR 3.39. Listed: 13.2565 d (33200 ppm, SNR 10.37, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.2565 d | 33200 | 5.03 | 10.37 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 10.56389 d | 15580 | 5.08 | 6.492 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (4514 and 21528 ppm): an eclipsing binary at 21.1278 d?) |
| 4.426898 d | 28710 | 0.684 | 5.839 | 6 | residue |
| 1.588882 d | 28730 | 0.249 | 5.604 | 14 | candidate |
| 2.650159 d | 9357 | 3.76 | 5.552 | 9 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1878 b subtracted; 54,814 points over 1238.54 d, white noise 613.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.12846 d | 349.7 | 1.03 | 5.932 | 6 | candidate |
| 0.7743546 d | 88.47 | 0.536 | 5.189 | 0 |  (0 transits with data) |
| 1.277839 d | 148.1 | 0.314 | 5.157 | 0 |  (0 transits with data) |
| 3.097404 d | 167.4 | 0.581 | 5.103 | 0 |  (0 transits with data) |
| 1.548717 d | 129.5 | 0.463 | 4.984 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
