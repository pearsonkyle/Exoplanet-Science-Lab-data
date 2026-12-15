# Kepler-1792

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138805992 | 4 | 2 min | 73,102 | 2460313 to 2460559 |
| Kepler | kplr003967326 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1792 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 210 | folded (SNR 33.6) | — | 0.02447 +0.00085 −0.00079 | 89.28 +0.48 −0.64 | 0.183 +0.158 −0.122 | 14.65 +0.52 −0.54 | 2.182 +0.076 −0.071 | 599 +43 −38 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 227 transits folded at one period: T0 2455803.13458 ± 0.00175, P 4.1957914 ± 0.0000205 d, 709 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1792 b folded, Kepler](figures/Kepler-1792_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1792 b subtracted; 72,771 points over 246.345 d, white noise 33860 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.643483 d | 10630 | 0.632 | 5.961 | 27 | candidate |
| 9.574402 d | 13900 | 0.77 | 5.488 | 11 | candidate |
| 0.6739084 d | 3027 | 1.13 | 5.349 | 148 | candidate |
| 1.019821 d | 3102 | 1.49 | 5.301 | 102 | candidate |
| 0.6249999 d | 3565 | 0.691 | 5.091 | 161 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1792 b subtracted; 41,854 points over 1238.54 d, white noise 469.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.509728 d | 122.4 | 30.6 | 11.75 | 94 | candidate (one transit deviates (epoch 4, 7.6σ; another planet's transit or a gap's edge?)) |
| 67.13502 d | 485.3 | 10.3 | 10.87 | 14 | residue |
| 33.5687 d | 364.8 | 9.67 | 10.26 | 24 | residue (inconsistent depths: χ²/dof 4.7; odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (164 and 505 ppm): an eclipsing binary at 67.1374 d?; secondary eclipse at phase 0.238, 68% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 22.38031 d | 238.9 | 11.5 | 9.193 | 41 | residue (inconsistent depths: χ²/dof 6.2) |
| 44.76297 d | 401.2 | 7.47 | 8.93 | 21 | threshold (inconsistent depths: χ²/dof 7.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

