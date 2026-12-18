# OGLE-TR-111

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 465390152 | 5 | 2 min | 89,670 | 2458570 to 2460775 |

## OGLE-TR-111 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-111 b subtracted; 86,772 points over 2204.63 d, white noise 379600 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.52034 d | 154700 | 1.86 | 13.92 | 81 | threshold (secondary eclipse at phase 0.466, 54% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 0.7601644 d | 88180 | 2.68 | 13.59 | 164 | threshold (odd/even depths differ by 4.6σ; odd/even depths differ by 3.7σ (74927 and 123360 ppm): an eclipsing binary at 1.5203 d?; odd/even transits offset by -48.6 min (6.9σ): an eccentric eclipsing binary at 1.5203 d?) |
| 3.040675 d | 160500 | 1.84 | 10.27 | 42 | alias (secondary eclipse at phase 0.499, 93% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 0.5064272 d | 63050 | 1.54 | 9.179 | 247 | threshold |
| 2.280502 d | 97830 | 2.72 | 8.735 | 53 | alias (odd/even depths differ by 3.4σ; odd/even transits offset by -52.8 min (4.2σ): an eccentric eclipsing binary at 4.5610 d?; secondary eclipse at phase 0.670, 84% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

