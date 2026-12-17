# Kepler-1933

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120103486 | 9 | 30 min, 10 min, 2 min | 68,214 | 2458683 to 2460533 |
| Kepler | kplr004814502 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1933 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 4.38) | — | — | — | — | — | — | — | not run |
| Kepler | 212 | folded (SNR 8.72) | — | 0.00927 +0.00061 −0.00068 | 88.72 +0.84 −0.73 | 0.296 +0.159 −0.195 | 13.13 +0.48 −0.48 | 2.758 +0.131 −0.163 | 86 +12 −12 | ok, 209 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455670.52669 ± 0.00306, P 4.9432959 ± 0.0000364 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1933 b folded, Kepler](figures/Kepler-1933_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1933 b subtracted; 67,803 points over 1849.75 d, white noise 2343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.78506 d | 1735 | 3.53 | 7.676 | 5 | candidate |
| 66.13894 d | 2613 | 1.95 | 7.646 | 3 | candidate |
| 43.50513 d | 2342 | 2.53 | 7.394 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 54.68112 d | 1738 | 5.4 | 7.381 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 36.27536 d | 1470 | 3.85 | 7.318 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1933 b subtracted; 50,368 points over 1437.38 d, white noise 110.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.43807 d | 484.8 | 10.1 | 16.16 | 23 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 26.2; odd/even depths differ by 6.0σ; odd/even depths differ by 5.8σ (320 and 667 ppm): an eclipsing binary at 98.8761 d?; odd/even transits offset by 110.5 min (3.5σ): an eccentric eclipsing binary at 98.8761 d?; secondary eclipse at phase 0.192, 96% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 85.67751 d | 508.2 | 17.4 | 15.91 | 12 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 67.3) |
| 42.84558 d | 336.3 | 14.7 | 14.03 | 25 | residue (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 34.1; odd/even depths differ by 7.4σ; odd/even depths differ by 7.2σ (181 and 526 ppm): an eclipsing binary at 85.6912 d?) |
| 36.72848 d | 257.1 | 20.1 | 13.36 | 28 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 31.5; secondary eclipse at phase 0.156, 60% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 55.43121 d | 382.3 | 10.7 | 11.96 | 18 | residue (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 44.4; odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (178 and 578 ppm): an eclipsing binary at 110.8624 d?; secondary eclipse at phase 0.634, 62% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

