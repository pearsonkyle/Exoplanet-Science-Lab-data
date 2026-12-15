# Kepler-1556

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121603852 | 2 | 2 min | 34,526 | 2460480 to 2460533 |
| Kepler | kplr005088400 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1556 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 13.4) | — | 0.01913 +0.00193 −0.00191 | 87.83 +0.24 −0.22 | 0.805 +0.060 −0.074 | 21.25 +0.94 −0.96 | 1.977 +0.253 −0.243 | 366 +78 −69 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455802.48442 ± 0.00172, P 8.8271397 ± 0.0000425 d, 302 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1556 b folded, Kepler](figures/Kepler-1556_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1556 b subtracted; 34,321 points over 53.2489 d, white noise 38570 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.46098 d | 19160 | 3.63 | 6.276 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 6.230951 d | 17480 | 0.667 | 5.167 | 9 | candidate |
| 2.492527 d | 10880 | 0.699 | 5.101 | 21 | candidate (one transit deviates (epoch 2, 3.8σ; another planet's transit or a gap's edge?)) |
| 8.016465 d | 11880 | 2.32 | 5.088 | 5 | candidate (single event: one transit carries 56% of the SNR²) |
| 3.780926 d | 14730 | 0.67 | 5.084 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1556 b subtracted; 54,741 points over 1238.54 d, white noise 381.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.24159 d | 226.7 | 9.52 | 11.63 | 33 | residue (inconsistent depths: χ²/dof 10.9) |
| 83.88365 d | 309.6 | 9 | 10.64 | 15 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 23.7) |
| 82.2277 d | 333.4 | 8.24 | 10.55 | 15 | candidate (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 22.3; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (493 and 197 ppm): an eclipsing binary at 164.4554 d?) |
| 94.29663 d | 436.8 | 5.74 | 10.32 | 13 | candidate (inconsistent depths: χ²/dof 23.1) |
| 17.68394 d | 142.2 | 8.93 | 9.967 | 65 | threshold (inconsistent depths: χ²/dof 7.7; odd/even transits offset by 176.1 min (4.0σ): an eccentric eclipsing binary at 35.3679 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

