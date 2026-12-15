# Kepler-1850

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158389981 | 11 | 30 min, 2 min, 10 min | 160,904 | 2458683 to 2460559 |
| Kepler | kplr007879433 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1850 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 193 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 965 | folded (SNR 16.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1033 transits folded at one period: T0 2455694.64290 ± 0.00117, P 1.3857888 ± 0.00000385 d, 74.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1850 b subtracted; 160,229 points over 1875.84 d, white noise 9662 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5899876 d | 4551 | 1.79 | 15.23 | 456 | threshold (secondary eclipse at phase 0.652, 92% of the transit's depth (SNR 14.1): a companion that bright is a star (eclipsing binary)) |
| 0.7837347 d | 4630 | 1.81 | 13.54 | 343 | threshold (secondary eclipse at phase 0.496, 99% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 0.9801998 d | 4621 | 1.79 | 12.02 | 274 | threshold (secondary eclipse at phase 0.393, 96% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 1.1756 d | 4524 | 1.93 | 11.09 | 231 | threshold (secondary eclipse at phase 0.330, 98% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 1.376639 d | 4496 | 1.87 | 10.08 | 198 | residue (secondary eclipse at phase 0.575, 101% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1850 b subtracted; 64,577 points over 1459.45 d, white noise 187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5890539 d | 26.86 | 1.16 | 8.389 | 813 | threshold |
| 0.7853949 d | 27.09 | 1.31 | 7.761 | 1095 | threshold (inconsistent depths: χ²/dof 1.2; secondary eclipse at phase 0.497, 92% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 1.178103 d | 35.39 | 0.984 | 7.202 | 4 | alias |
| 1.374458 d | 31.54 | 1.43 | 7.126 | 865 | residue |
| 0.9817277 d | 31.49 | 1.01 | 7.107 | 63 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

