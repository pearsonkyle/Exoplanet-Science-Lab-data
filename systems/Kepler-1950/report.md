# Kepler-1950

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158388625 | 4 | 2 min | 66,761 | 2460313 to 2460533 |
| Kepler | kplr007103919 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1950 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 12.3) | — | 0.01213 +0.00095 −0.00078 | 88.41 +0.87 −0.70 | 0.651 +0.138 −0.296 | 23.53 +4.46 −3.87 | 2.732 +0.163 −0.237 | 147 +24 −18 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455695.34883 ± 0.00244, P 10.7769567 ± 0.0000671 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1950 b folded, Kepler](figures/Kepler-1950_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1950 b subtracted; 66,375 points over 220.275 d, white noise 15040 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.176138 d | 3028 | 2.49 | 6.317 | 18 | candidate |
| 64.25241 d | 10220 | 1.94 | 5.87 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 19.55238 d | 4617 | 3.31 | 5.757 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 1.147589 d | 3784 | 0.282 | 5.6 | 80 | candidate |
| 5.399446 d | 3905 | 1.38 | 5.516 | 15 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1950 b subtracted; 64,529 points over 1459.45 d, white noise 245.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.62192 d | 234.8 | 5.81 | 10.62 | 14 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 13.1; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (322 and 141 ppm): an eclipsing binary at 165.2438 d?) |
| 32.35228 d | 130.8 | 5.88 | 10.27 | 41 | residue (inconsistent depths: χ²/dof 5.4) |
| 61.06244 d | 184.2 | 5.25 | 9.848 | 21 | threshold (inconsistent depths: χ²/dof 8.4) |
| 91.59255 d | 185.5 | 7.14 | 9.68 | 15 | candidate (inconsistent depths: χ²/dof 10.5) |
| 64.70596 d | 194.4 | 4.54 | 9.509 | 21 | alias (inconsistent depths: χ²/dof 6.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

