# Kepler-407

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405688133 | 13 | 30 min, 2 min | 184,544 | 2458683 to 2460559 |
| Kepler | kplr011600889 | 27 | 29 min, 59 s | 823,003 | 2454954 to 2456424 |

## Kepler-407 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 447 | not recovered (fold SNR 6.66) | — | — | — | — | — | — | — | not run |
| Kepler | 1604 | folded (SNR 65.5) | — | 0.01043 +0.00033 −0.00033 | 85.48 +2.78 −2.56 | 0.242 +0.128 −0.146 | 3.08 +0.09 −0.10 | 1.651 +0.050 −0.041 | 109 +7 −7 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1689 transits folded at one period: T0 2455688.64802 ± 0.00142, P 0.6693092 ± 0.00000224 d, 115 ppm in the fold.

Kepler fit: 118 of 821 windows fitted (one in 7), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-407 b folded, Kepler](figures/Kepler-407_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-407 b subtracted; 183,672 points over 1875.82 d, white noise 3022 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.45564 d | 1092 | 6.25 | 5.991 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 3.400943 d | 647 | 0.352 | 5.477 | 76 | candidate |
| 85.45787 d | 1156 | 4.5 | 5.427 | 3 | candidate (single event: one transit carries 77% of the SNR²) |
| 77.34806 d | 937.9 | 2.68 | 5.304 | 5 | candidate |
| 6.799315 d | 505.4 | 0.898 | 4.884 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-407 b subtracted; 820,731 points over 1470.42 d, white noise 104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.669313 d | 8.886 | 4.46 | 9.459 | 1612 | residue (inconsistent depths: χ²/dof 2.3) |
| 91.22831 d | 66.64 | 8.53 | 9.315 | 14 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 28.1; odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (96 and 40 ppm): an eclipsing binary at 182.4566 d?) |
| 63.58124 d | 66.26 | 6.34 | 9.196 | 17 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.5σ (27 and 106 ppm): an eclipsing binary at 127.1625 d?) |
| 95.68191 d | 82.11 | 5.81 | 8.988 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (128 and 44 ppm): an eclipsing binary at 191.3638 d?) |
| 36.30462 d | 54.55 | 4.89 | 8.283 | 29 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 29, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (75 and 35 ppm): an eclipsing binary at 72.6092 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

