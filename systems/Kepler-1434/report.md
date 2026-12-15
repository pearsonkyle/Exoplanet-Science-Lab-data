# Kepler-1434

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27534458 | 12 | 30 min, 2 min, 3 min | 169,276 | 2458683 to 2460584 |
| Kepler | kplr012416661 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1434 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 4.15) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 10.7) | — | 0.00578 +0.00029 −0.00030 | 85.42 +0.61 −0.59 | 0.663 +0.054 −0.073 | 8.26 +0.37 −0.37 | 5.661 +0.312 −0.272 | 33 +3 −3 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455692.76307 ± 0.00537, P 8.0533528 ± 0.000102 d, 29.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1434 b folded, Kepler](figures/Kepler-1434_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1434 b subtracted; 168,481 points over 1900.95 d, white noise 2577 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.661 d | 1114 | 7.75 | 7.553 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 94.81784 d | 1103 | 6.01 | 7.3 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 17, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.7σ (584 and 1711 ppm): an eclipsing binary at 189.6357 d?) |
| 81.46048 d | 798.1 | 6.02 | 6.989 | 5 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 8.5; odd/even depths differ by 5.3σ; odd/even depths differ by 4.7σ (259 and 1340 ppm): an eclipsing binary at 162.9210 d?) |
| 69.28349 d | 1474 | 3.33 | 6.976 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 97.74221 d | 761.1 | 8.43 | 6.831 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 18, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (1479 and 530 ppm): an eclipsing binary at 195.4844 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1434 b subtracted; 65,044 points over 1470.42 d, white noise 85.83 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.875925 d | 17.5 | 5.31 | 5.796 | 148 | candidate |
| 44.3766 d | 43.83 | 4.54 | 5.739 | 27 | candidate |
| 7.171742 d | 25.54 | 1.57 | 5.45 | 175 | candidate |
| 10.14869 d | 13.62 | 8.35 | 5.31 | 132 | candidate |
| 2.390555 d | 11.98 | 2.19 | 5.178 | 558 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

