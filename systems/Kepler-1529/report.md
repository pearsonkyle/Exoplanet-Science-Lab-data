# Kepler-1529

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122137575 | 2 | 2 min | 34,205 | 2460480 to 2460559 |
| Kepler | kplr005784777 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1529 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 253 | folded (SNR 14.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 272 transits folded at one period: T0 2455696.59262 ± 0.0012, P 5.3390506 ± 0.0000153 d, 587 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1529 b subtracted; 34,014 points over 79.3179 d, white noise 34320 ppm; periods 0.5 to 31.826 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7530105 d | 5734 | 0.817 | 5.761 | 62 | candidate |
| 0.8661747 d | 7705 | 0.478 | 5.697 | 55 | candidate |
| 0.7822397 d | 7727 | 0.412 | 5.603 | 62 | candidate |
| 4.14997 d | 8095 | 2.66 | 5.498 | 10 | candidate |
| 4.459368 d | 9117 | 1.65 | 5.346 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1529 b subtracted; 64,451 points over 1459.45 d, white noise 437.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Listed: 6.487997 d (598.2 ppm, SNR 26.61, 218 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.487997 d | 598.2 | 21.2 | 26.61 | 218 | threshold (inconsistent depths: χ²/dof 1.7) |
| 90.76412 d | 3509 | 7.18 | 23.08 | 13 | residue (inconsistent depths: χ²/dof 5.0; secondary eclipse at phase 0.353, 91% of the transit's depth (SNR 22.9): a companion that bright is a star (eclipsing binary)) |
| 45.3821 d | 1834 | 7.97 | 19.12 | 31 | residue (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 12.4σ; odd/even depths differ by 12.2σ (705 and 3055 ppm): an eclipsing binary at 90.7642 d?; secondary eclipse at phase 0.294, 92% of the transit's depth (SNR 16.9): a companion that bright is a star (eclipsing binary)) |
| 0.6051181 d | 220.1 | 5.4 | 18.55 | 2216 | threshold (inconsistent depths: χ²/dof 3.4) |
| 0.7439201 d | 214.6 | 7.12 | 16.85 | 1811 | residue (inconsistent depths: χ²/dof 3.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

