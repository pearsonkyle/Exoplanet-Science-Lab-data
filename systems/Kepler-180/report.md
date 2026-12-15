# Kepler-180

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27532033 | 6 | 2 min | 101,169 | 2460313 to 2460584 |
| Kepler | kplr011669239 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-180 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 16.8) | — | 0.01346 +0.00065 −0.00070 | 88.75 +0.36 −0.27 | 0.536 +0.097 −0.144 | 24.57 +1.14 −1.03 | 3.705 +0.261 −0.265 | 181 +18 −18 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455700.35359 ± 0.00307, P 13.8174434 ± 0.000101 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-180 b folded, Kepler](figures/Kepler-180_b_kepler_fold.svg)

## Kepler-180 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 36.7) | — | 0.02189 +0.00047 −0.00042 | 89.68 +0.17 −0.14 | 0.293 +0.110 −0.154 | 52.11 +1.69 −2.21 | 6.017 +0.065 −0.057 | 479 +21 −18 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455681.85628 ± 0.00488, P 41.8852702 ± 0.000485 d, 514 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-180 c folded, Kepler](figures/Kepler-180_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-180 b, Kepler-180 c subtracted; 100,604 points over 271.472 d, white noise 14690 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.71329 d | 14030 | 0.758 | 8.25 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 5, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.8σ (22345 and 5981 ppm): an eclipsing binary at 79.4266 d?) |
| 34.15632 d | 9880 | 1.35 | 7.598 | 4 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 6, 4.2σ; another planet's transit or a gap's edge?)) |
| 19.87341 d | 8609 | 0.791 | 7.319 | 8 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (12305 and 5014 ppm): an eclipsing binary at 39.7468 d?) |
| 18.1878 d | 6084 | 1.29 | 6.594 | 8 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?)) |
| 12.58197 d | 6540 | 0.895 | 6.251 | 9 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 18, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-180 b, Kepler-180 c subtracted; 64,524 points over 1459.45 d, white noise 240.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.555377 d | 67.19 | 2.37 | 7.229 | 173 | threshold |
| 15.11071 d | 92.07 | 2.43 | 7.094 | 86 | alias |
| 45.33376 d | 196.4 | 1.23 | 6.35 | 14 | unstable |
| 38.10254 d | 156.2 | 1.59 | 5.992 | 30 | unstable |
| 4.838779 d | 80.25 | 0.641 | 5.749 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

