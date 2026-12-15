# Kepler-1481

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299219860 | 5 | 2 min | 80,502 | 2460313 to 2460559 |
| Kepler | kplr011657614 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1481 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 227 | folded (SNR 14.4) | — | 0.01386 +0.00063 −0.00061 | 89.37 +0.44 −0.51 | 0.196 +0.153 −0.135 | 17.93 +0.54 −0.59 | 2.501 +0.078 −0.092 | 192 +18 −17 | ok, 131 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 245 transits folded at one period: T0 2455691.76299 ± 0.00202, P 5.9422143 ± 0.0000285 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1481 b folded, Kepler](figures/Kepler-1481_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1481 b subtracted; 80,036 points over 246.343 d, white noise 14100 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.115507 d | 5414 | 0.542 | 6.91 | 27 | candidate |
| 15.08651 d | 4751 | 2 | 5.669 | 7 | alias (single event: one transit carries 60% of the SNR²) |
| 0.8199977 d | 2183 | 0.425 | 5.571 | 137 | candidate |
| 20.30076 d | 4761 | 1.85 | 5.435 | 7 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 3.185325 d | 4120 | 0.423 | 5.432 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1481 b subtracted; 64,540 points over 1459.45 d, white noise 316.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.18882 d | 477.2 | 6.4 | 16.54 | 17 | residue (inconsistent depths: χ²/dof 8.5; secondary eclipse at phase 0.282, 93% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 41.61085 d | 268 | 7.4 | 13.73 | 33 | residue (inconsistent depths: χ²/dof 14.0; odd/even transits offset by 130.5 min (5.0σ): an eccentric eclipsing binary at 83.2217 d?) |
| 85.87727 d | 483 | 3.82 | 11.82 | 15 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 32.3) |
| 0.8942853 d | 37.76 | 5.96 | 11.76 | 1503 | residue (inconsistent depths: χ²/dof 3.3) |
| 50.52735 d | 295 | 5.9 | 11.65 | 25 | residue (inconsistent depths: χ²/dof 11.8; odd/even depths differ by 9.4σ; odd/even depths differ by 9.4σ (529 and 51 ppm): an eclipsing binary at 101.0547 d?; secondary eclipse at phase 0.645, 69% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

