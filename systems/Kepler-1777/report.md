# Kepler-1777

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122374509 | 7 | 30 min, 2 min, 10 min | 80,647 | 2458683 to 2460533 |
| Kepler | kplr002438513 | 25 | 29 min, 59 s | 641,613 | 2454965 to 2456391 |

## Kepler-1777 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 25.1) | — | 0.02115 +0.00059 −0.00054 | 88.34 +0.14 −0.15 | 0.737 +0.034 −0.034 | 25.46 +1.15 −1.07 | 2.583 +0.057 −0.067 | 447 +25 −23 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455678.74206 ± 0.00207, P 12.1841642 ± 0.0000613 d, 394 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1777 b folded, Kepler](figures/Kepler-1777_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1777 b subtracted; 80,307 points over 1849.77 d, white noise 12660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.45469 d | 511900 | 3.16 | 130.8 | 1 | alias (1 transit with data) |
| 95.31211 d | 511000 | 3.18 | 130.8 | 1 | threshold (1 transit with data; odd/even depths differ by 73.1σ (28706 and 518001 ppm): an eclipsing binary at 190.6242 d?; odd/even transits offset by 79.1 min (6.0σ): an eccentric eclipsing binary at 190.6242 d?) |
| 83.21698 d | 197400 | 2.9 | 82.12 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 80.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 101.4σ; odd/even depths differ by 102.5σ (12753 and 529703 ppm): an eclipsing binary at 166.4340 d?) |
| 56.81805 d | 182300 | 2.9 | 78.61 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 84.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 104.1σ; odd/even depths differ by 104.6σ (9502 and 529184 ppm): an eclipsing binary at 113.6361 d?) |
| 82.31352 d | 186000 | 2.91 | 78.2 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 83.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 104.5σ; odd/even depths differ by 105.0σ (1977 and 528728 ppm): an eclipsing binary at 164.6270 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1777 b subtracted; 639,595 points over 1426.42 d, white noise 245.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Listed: 8.360646 d (115.3 ppm, SNR 13.57, 144 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.360646 d | 115.3 | 6.23 | 13.57 | 144 | threshold (inconsistent depths: χ²/dof 3.3) |
| 16.72137 d | 125.4 | 6.39 | 10.56 | 72 | alias (inconsistent depths: χ²/dof 3.6; secondary eclipse at phase 0.502, 69% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 25.08207 d | 147.9 | 6.21 | 10.15 | 49 | alias (inconsistent depths: χ²/dof 4.1) |
| 4.180311 d | 61.92 | 5.7 | 9.854 | 288 | alias (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 9.1σ; odd/even depths differ by 8.7σ (119 and 11 ppm): an eclipsing binary at 8.3606 d?) |
| 91.45475 d | 263.7 | 5.4 | 9.232 | 14 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 13.3; odd/even depths differ by 5.0σ; odd/even depths differ by 4.5σ (136 and 395 ppm): an eclipsing binary at 182.9095 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

