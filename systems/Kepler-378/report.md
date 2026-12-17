# Kepler-378

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271354634 | 9 | 30 min, 2 min | 130,091 | 2458683 to 2460559 |
| Kepler | kplr009718066 | 28 | 29 min, 59 s | 772,675 | 2454954 to 2456391 |

## Kepler-378 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 16.7) | — | 0.01220 +0.00055 −0.00052 | 88.59 +0.07 −0.07 | 0.849 +0.015 −0.019 | 34.54 +1.21 −1.07 | 1.963 +0.076 −0.064 | 149 +14 −13 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455667.48527 ± 0.0018, P 16.0923176 ± 0.0000699 d, 97.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-378 b folded, Kepler](figures/Kepler-378_b_kepler_fold.svg)

## Kepler-378 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.06) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 11.5) | — | 0.00962 +0.00053 −0.00047 | 89.14 +0.06 −0.06 | 0.774 +0.034 −0.045 | 51.13 +1.76 −1.61 | 2.795 +0.190 −0.151 | 93 +10 −9 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455685.56473 ± 0.00253, P 28.9058977 ± 0.000176 d, 73.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-378 c folded, Kepler](figures/Kepler-378_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-378 b, Kepler-378 c subtracted; 129,559 points over 1875.82 d, white noise 3035 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.07088 d | 2034 | 1.2 | 5.911 | 3 | candidate |
| 97.29438 d | 1490 | 1.97 | 5.815 | 3 | candidate |
| 7.203099 d | 739.2 | 0.754 | 5.51 | 26 | alias |
| 5.750096 d | 723.5 | 0.547 | 5.228 | 32 | alias |
| 1.317577 d | 294.3 | 0.79 | 5.19 | 138 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-378 b, Kepler-378 c subtracted; 769,610 points over 1437.39 d, white noise 116.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.71533 d | 341.4 | 0.67 | 12.1 | 5 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 9, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ) |
| 85.1687 d | 203.2 | 0.941 | 11.15 | 7 | threshold (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 49.4; odd/even depths differ by 6.6σ; odd/even depths differ by 3.8σ (124 and 262 ppm): an eclipsing binary at 170.3374 d?) |
| 81.99981 d | 203.6 | 1.11 | 10.92 | 9 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 42.1; odd/even depths differ by 10.3σ; odd/even depths differ by 7.0σ (51 and 313 ppm): an eclipsing binary at 163.9996 d?) |
| 99.69746 d | 122 | 2.84 | 9.496 | 11 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 37.5; odd/even depths differ by 5.2σ; odd/even depths differ by 5.7σ (73 and 228 ppm): an eclipsing binary at 199.3949 d?) |
| 29.81957 d | 94.09 | 1.21 | 9.396 | 28 | unstable (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 11.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

