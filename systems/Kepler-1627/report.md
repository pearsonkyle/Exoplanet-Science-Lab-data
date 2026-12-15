# Kepler-1627

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120105470 | 9 | 30 min, 2 min | 124,716 | 2458683 to 2460533 |
| Kepler | kplr006184894 | 15 | 29 min, 59 s | 173,606 | 2454954 to 2456391 |

## Kepler-1627 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| Kepler | 134 | folded (SNR 11.6) | — | 0.03510 +0.00197 −0.00189 | 88.59 +0.82 −0.65 | 0.451 +0.155 −0.246 | 18.29 +1.67 −1.59 | 2.786 +0.140 −0.143 | 1232 +142 −129 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 148 transits folded at one period: T0 2455674.06738 ± 0.00174, P 7.2026649 ± 0.0000301 d, 1270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1627 b folded, Kepler](figures/Kepler-1627_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1627 b subtracted; 124,038 points over 1849.77 d, white noise 4480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.2254 d | 7402 | 19.4 | 12.2 | 3 | residue (single event: one transit carries 51% of the SNR²) |
| 69.30167 d | 6842 | 17.9 | 9.982 | 3 | residue (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 4, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (8498 and 779 ppm): an eclipsing binary at 138.6033 d?) |
| 2.597759 d | 1677 | 10 | 9.856 | 89 | alias (inconsistent depths: χ²/dof 2.1) |
| 46.21005 d | 5533 | 21.1 | 9.742 | 4 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?)) |
| 92.42011 d | 5533 | 21.1 | 9.742 | 4 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 7, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1627 b subtracted; 172,724 points over 1437.38 d, white noise 284.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.600812 d | 1134 | 9.98 | 21.34 | 376 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.453, 36% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 1.298161 d | 555.3 | 13.2 | 16.86 | 749 | threshold (inconsistent depths: χ²/dof 2.5; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (681 and 471 ppm): an eclipsing binary at 2.5963 d?; odd/even transits offset by -154.9 min (4.6σ): an eccentric eclipsing binary at 2.5963 d?) |
| 7.802763 d | 1301 | 13.2 | 16.14 | 123 | alias (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.318, 77% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 5.201465 d | 1005 | 12.6 | 15.01 | 190 | alias (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.521, 103% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 93.63227 d | 4378 | 6.97 | 12.7 | 11 | residue (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 11.8; odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (1891 and 5599 ppm): an eclipsing binary at 187.2645 d?; secondary eclipse at phase 0.692, 94% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

