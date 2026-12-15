# Kepler-1849

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399821807 | 3 | 2 min | 50,111 | 2459770 to 2460533 |
| Kepler | kplr005942949 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1849 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 12.5) | — | 0.02318 +0.00104 −0.00111 | 89.70 +0.13 −0.09 | 0.433 +0.110 −0.176 | 82.61 +4.32 −4.01 | 4.896 +0.197 −0.165 | 537 +49 −50 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455666.74783 ± 0.00413, P 57.2933566 ± 0.000574 d, 531 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1849 b folded, Kepler](figures/Kepler-1849_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1849 b subtracted; 49,842 points over 763.238 d, white noise 34910 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.5156 d | 30400 | 1.55 | 7.278 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 44.54587 d | 30400 | 1.55 | 7.278 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 41.92553 d | 30400 | 1.55 | 7.278 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 39.59633 d | 30400 | 1.55 | 7.278 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 37.51231 d | 30400 | 1.55 | 7.278 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1849 b subtracted; 50,007 points over 1426.41 d, white noise 530.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.94083 d | 1110 | 5 | 16.5 | 8 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 42.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.7σ; odd/even depths differ by 19.7σ (2840 and 83 ppm): an eclipsing binary at 199.8817 d?) |
| 85.21272 d | 896.2 | 5.15 | 15.8 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 42.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.2σ (211 and 1292 ppm): an eclipsing binary at 170.4254 d?) |
| 87.35766 d | 861.3 | 5.18 | 15.42 | 11 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 203.3; odd/even depths differ by 11.9σ; odd/even depths differ by 11.6σ (1361 and -17 ppm): an eclipsing binary at 174.7153 d?) |
| 90.27198 d | 762.2 | 5.69 | 14.73 | 12 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 44.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 9.3σ (1156 and 158 ppm): an eclipsing binary at 180.5440 d?) |
| 81.21318 d | 830.1 | 5.06 | 14.54 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 43.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.6σ; odd/even depths differ by 19.8σ (64 and 2440 ppm): an eclipsing binary at 162.4264 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

