# Kepler-1131

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27642556 | 4 | 2 min | 67,273 | 2460368 to 2460584 |
| Kepler | kplr011410904 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1131 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 386 | folded (SNR 16.4) | — | 0.01338 +0.00053 −0.00045 | 87.91 +1.40 −1.61 | 0.334 +0.200 −0.221 | 9.15 +0.51 −0.91 | 2.827 +0.080 −0.103 | 179 +15 −12 | ok, 374 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455695.40545 ± 0.00231, P 3.5323201 ± 0.0000194 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1131 b folded, Kepler](figures/Kepler-1131_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1131 b subtracted; 66,931 points over 216.64 d, white noise 27310 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.962245 d | 5935 | 2 | 5.514 | 15 | candidate |
| 4.494838 d | 6273 | 1.07 | 5.194 | 21 | alias (one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 2.141253 d | 4762 | 0.777 | 4.795 | 43 | candidate |
| 11.52399 d | 12450 | 0.628 | 4.747 | 8 | candidate |
| 0.8810743 d | 3478 | 0.535 | 4.545 | 105 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1131 b subtracted; 64,537 points over 1459.45 d, white noise 340.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.54071 d | 338.4 | 10.9 | 12.18 | 24 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 14.9; secondary eclipse at phase 0.812, 69% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 67.07964 d | 352.5 | 7.6 | 10.31 | 22 | residue (inconsistent depths: χ²/dof 6.3; secondary eclipse at phase 0.683, 92% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 1.0657 d | 47.73 | 7.15 | 10.13 | 1265 | threshold (inconsistent depths: χ²/dof 2.7) |
| 45.92376 d | 234.7 | 12.1 | 10.05 | 31 | residue (inconsistent depths: χ²/dof 8.3; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (310 and 165 ppm): an eclipsing binary at 91.8475 d?) |
| 1.315243 d | 34.31 | 13.1 | 8.809 | 1039 | residue (inconsistent depths: χ²/dof 3.5; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (21 and 48 ppm): an eclipsing binary at 2.6305 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

