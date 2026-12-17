# Kepler-637

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137626872 | 9 | 30 min, 10 min, 2 min | 89,293 | 2458683 to 2460559 |
| Kepler | kplr006125481 | 16 | 29 min, 59 s | 99,218 | 2454965 to 2456424 |

## Kepler-637 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 35.6) | — | 0.01772 +0.00034 −0.00036 | 88.89 +0.13 −0.11 | 0.634 +0.037 −0.049 | 32.92 +1.38 −1.40 | 4.299 +0.062 −0.058 | 314 +12 −12 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455686.73118 ± 0.00364, P 23.2057760 ± 0.0002 d, 310 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-637 b folded, Kepler](figures/Kepler-637_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-637 b subtracted; 88,811 points over 1875.84 d, white noise 4807 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.7145 d | 84800 | 0.601 | 20.18 | 0 |  (0 transits with data) |
| 61.80967 d | 84800 | 0.601 | 20.18 | 0 |  (0 transits with data) |
| 87.00508 d | 71740 | 0.804 | 17.88 | 0 |  (0 transits with data) |
| 93.92856 d | 18990 | 1.25 | 12.2 | 3 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 127.7) |
| 85.92748 d | 11100 | 2.23 | 6.672 | 3 | candidate (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 15.2; odd/even depths differ by 4.3σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-637 b subtracted; 98,885 points over 1459.45 d, white noise 132.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.70209 d | 192.2 | 7.55 | 13.73 | 12 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 6, 30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 9.4σ (50 and 314 ppm): an eclipsing binary at 199.4042 d?) |
| 87.052 d | 212.3 | 4.31 | 13.53 | 15 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 81.7; odd/even depths differ by 9.5σ; odd/even depths differ by 9.6σ (341 and 36 ppm): an eclipsing binary at 174.1040 d?) |
| 79.50123 d | 205.8 | 4.62 | 13.1 | 14 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 7, 31.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.6σ (322 and 48 ppm): an eclipsing binary at 159.0025 d?) |
| 81.25804 d | 192 | 5.04 | 12.98 | 15 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 7, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (292 and 76 ppm): an eclipsing binary at 162.5161 d?) |
| 75.30151 d | 178.1 | 4.16 | 11.68 | 16 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 32.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.4σ (28 and 289 ppm): an eclipsing binary at 150.6030 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

