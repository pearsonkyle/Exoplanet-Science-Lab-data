# Kepler-909

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159096688 | 11 | 30 min, 2 min | 156,794 | 2458683 to 2460559 |
| Kepler | kplr009015738 | 10 | 29 min, 59 s | 134,651 | 2455003 to 2456391 |

## Kepler-909 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 21.2) | — | 0.01218 +0.00039 −0.00042 | 87.77 +0.11 −0.11 | 0.836 +0.018 −0.021 | 21.43 +0.73 −0.65 | 2.836 +0.099 −0.099 | 148 +10 −10 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455696.92189 ± 0.00201, P 13.9329443 ± 0.0000699 d, 121 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-909 b folded, Kepler](figures/Kepler-909_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-909 b subtracted; 156,057 points over 1875.82 d, white noise 1908 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.92315 d | 903.8 | 7.54 | 7.712 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 78.83281 d | 2227 | 0.962 | 7.613 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 91.615 d | 1068 | 4.18 | 7.391 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 92.75519 d | 1634 | 2.13 | 7.28 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 48.17838 d | 512.3 | 4.51 | 6.563 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 37, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-909 b subtracted; 134,025 points over 1388.16 d, white noise 55.28 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.5583 d | 208.7 | 0.735 | 9.289 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 16, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 4.0σ (122 and 306 ppm): an eclipsing binary at 161.1166 d?) |
| 55.64003 d | 165.3 | 0.535 | 7.785 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 23, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 5.0σ (269 and 57 ppm): an eclipsing binary at 111.2801 d?) |
| 40.29785 d | 140.9 | 0.521 | 7.573 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 79.4; odd/even depths differ by 9.1σ; odd/even depths differ by 5.6σ (44 and 256 ppm): an eclipsing binary at 80.5957 d?) |
| 26.85588 d | 53.9 | 1.59 | 5.92 | 27 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 10.7) |
| 5.752935 d | 14.31 | 5.98 | 5.82 | 117 | alias (inconsistent depths: χ²/dof 3.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

