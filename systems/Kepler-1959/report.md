# Kepler-1959

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272173269 | 4 | 2 min | 74,270 | 2460313 to 2460559 |
| Kepler | kplr008636600 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1959 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 210 | folded (SNR 13.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 226 transits folded at one period: T0 2455692.61434 ± 0.00101, P 6.3866687 ± 0.0000153 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1959 b subtracted; 73,943 points over 246.344 d, white noise 15300 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6187856 d | 3952 | 1.89 | 13.52 | 168 | threshold (odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (2927 and 5025 ppm): an eclipsing binary at 1.2376 d?; secondary eclipse at phase 0.659, 91% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 0.8250164 d | 4471 | 1.99 | 13.43 | 126 | threshold (secondary eclipse at phase 0.486, 94% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 1.237575 d | 5045 | 1.88 | 12.06 | 83 | threshold (secondary eclipse at phase 0.664, 87% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |
| 1.031329 d | 4146 | 1.78 | 10.63 | 99 | threshold (secondary eclipse at phase 0.801, 92% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 1.650036 d | 4527 | 1.99 | 9.837 | 65 | alias (secondary eclipse at phase 0.242, 95% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1959 b subtracted; 64,530 points over 1459.45 d, white noise 238.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.38516 d | 307.9 | 4.48 | 11.02 | 14 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 26.9; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (246 and 421 ppm): an eclipsing binary at 184.7703 d?) |
| 80.88208 d | 193.3 | 7.57 | 10.48 | 18 | threshold (inconsistent depths: χ²/dof 15.6; odd/even depths differ by 4.4σ; odd/even depths differ by 4.1σ (277 and 127 ppm): an eclipsing binary at 161.7642 d?) |
| 57.47569 d | 179.6 | 6.75 | 10.44 | 23 | threshold (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (255 and 121 ppm): an eclipsing binary at 114.9514 d?; secondary eclipse at phase 0.445, 78% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 46.19271 d | 192.1 | 4.78 | 10 | 28 | alias (inconsistent depths: χ²/dof 16.2; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (92 and 299 ppm): an eclipsing binary at 92.3854 d?) |
| 31.91993 d | 101.5 | 8.5 | 9.269 | 44 | residue (inconsistent depths: χ²/dof 13.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

