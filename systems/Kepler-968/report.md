# Kepler-968

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350814607 | 9 | 2 min | 144,829 | 2459391 to 2460559 |
| Kepler | kplr011853878 | 14 | 29 min | 51,504 | 2454965 to 2456424 |

## KOI-1833 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | folded (SNR 40.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 150 transits folded at one period: T0 2455696.37174 ± 0.000968, P 7.6843405 ± 0.0000177 d, 945 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-968 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 287 | folded (SNR 48.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455693.25397 ± 0.0014, P 3.6929890 ± 0.0000122 d, 634 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-968 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 29.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455695.21798 ± 0.00129, P 5.7094120 ± 0.0000175 d, 475 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-968 b, Kepler-968 c, KOI-1833 d subtracted; 144,099 points over 1168.55 d, white noise 8928 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.70328 d | 5581 | 3.55 | 7.864 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 64.53008 d | 3744 | 5.91 | 7.192 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 69.58383 d | 4161 | 5.4 | 7.024 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 36.17387 d | 4801 | 0.963 | 6.153 | 6 | candidate (single event: one transit carries 54% of the SNR²) |
| 13.91135 d | 3709 | 0.586 | 5.468 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-968 b, Kepler-968 c, KOI-1833 d subtracted; 51,314 points over 1459.45 d, white noise 266.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.22501 d | 398.1 | 8.49 | 16.42 | 16 | residue (inconsistent depths: χ²/dof 9.6; odd/even transits offset by -53.9 min (3.0σ): an eccentric eclipsing binary at 148.4500 d?; secondary eclipse at phase 0.234, 53% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 37.11355 d | 246.4 | 8.42 | 13.64 | 29 | residue (inconsistent depths: χ²/dof 8.7; odd/even depths differ by 9.2σ; odd/even depths differ by 8.9σ (76 and 399 ppm): an eclipsing binary at 74.2271 d?; secondary eclipse at phase 0.471, 55% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 85.6567 d | 439.2 | 5.66 | 12.72 | 12 | residue (inconsistent depths: χ²/dof 20.4; odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (636 and 337 ppm): an eclipsing binary at 171.3134 d?) |
| 68.51831 d | 274.5 | 10.3 | 12.25 | 15 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 16.0; odd/even depths differ by 3.2σ; odd/even transits offset by 200.1 min (5.3σ): an eccentric eclipsing binary at 137.0366 d?) |
| 52.98861 d | 260.5 | 8.05 | 11.9 | 21 | residue (inconsistent depths: χ²/dof 17.4; odd/even depths differ by 7.3σ; odd/even depths differ by 7.4σ (91 and 417 ppm): an eclipsing binary at 105.9772 d?; secondary eclipse at phase 0.212, 72% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

