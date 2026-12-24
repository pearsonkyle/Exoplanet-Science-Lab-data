# Kepler-1541

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48353902 | 12 | 30 min, 10 min, 2 min | 101,980 | 2458683 to 2460559 |
| Kepler | kplr010714072 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1541 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 161 | folded (SNR 12) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 173 transits folded at one period: T0 2455697.82840 ± 0.00159, P 8.4068967 ± 0.0000317 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1541 b subtracted; 101,405 points over 1875.84 d, white noise 6551 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.52537 d | 114500 | 0.483 | 24.08 | 0 |  (0 transits with data) |
| 51.55657 d | 68750 | 0.266 | 19.05 | 0 | threshold (0 transits with data) |
| 98.42487 d | 59550 | 0.318 | 18.48 | 0 | threshold (0 transits with data) |
| 99.43517 d | 46070 | 0.646 | 14.34 | 0 | threshold (0 transits with data) |
| 27.72759 d | 10740 | 0.235 | 9.289 | 5 | candidate (odd/even depths differ by 4.4σ (5429 and 15802 ppm): an eclipsing binary at 55.4552 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1541 b subtracted; 64,487 points over 1459.45 d, white noise 175.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.62627 d | 246.5 | 6.66 | 19.27 | 40 | residue (inconsistent depths: χ²/dof 10.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (193 and 304 ppm): an eclipsing binary at 67.2525 d?; secondary eclipse at phase 0.760, 53% of the transit's depth (SNR 10.4): a companion that bright is a star (eclipsing binary)) |
| 67.25321 d | 299 | 6.84 | 16.65 | 21 | residue (inconsistent depths: χ²/dof 10.1; secondary eclipse at phase 0.500, 60% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 16.81351 d | 104.6 | 7.18 | 12.34 | 82 | residue (inconsistent depths: χ²/dof 14.1; odd/even depths differ by 14.5σ; odd/even depths differ by 13.6σ (234 and 4 ppm): an eclipsing binary at 33.6270 d?) |
| 84.06992 d | 227.4 | 7.36 | 12.07 | 16 | residue (inconsistent depths: χ²/dof 12.9; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (332 and 122 ppm): an eclipsing binary at 168.1398 d?) |
| 6.724974 d | 67.21 | 6.29 | 11.76 | 206 | residue (inconsistent depths: χ²/dof 4.5; odd/even depths differ by 3.0σ (50 and 85 ppm): an eclipsing binary at 13.4499 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
