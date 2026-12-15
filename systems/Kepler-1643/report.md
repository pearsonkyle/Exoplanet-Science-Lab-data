# Kepler-1643

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239307743 | 9 | 30 min, 10 min, 3 min | 39,474 | 2458683 to 2460559 |
| Kepler | kplr008653134 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1643 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.78) | — | — | — | — | — | — | — | not run |
| Kepler | 254 | folded (SNR 11.3) | — | 0.02089 +0.00117 −0.00115 | 88.26 +0.67 −0.46 | 0.450 +0.112 −0.173 | 14.89 +0.52 −0.50 | 2.509 +0.158 −0.151 | 436 +50 −47 | ok, 209 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 272 transits folded at one period: T0 2455693.98076 ± 0.00178, P 5.3426567 ± 0.0000226 d, 449 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1643 b folded, Kepler](figures/Kepler-1643_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1643 b subtracted; 38,763 points over 1875.84 d, white noise 129300 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 184000000. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7708901 d | 16630 | 1.23 | 6.367 | 165 | alias (inconsistent depths: χ²/dof 6.1; odd/even depths differ by 3.0σ) |
| 0.6978957 d | 20710 | 0.516 | 5.239 | 171 | candidate (inconsistent depths: χ²/dof 4.9; odd/even depths differ by 3.6σ; odd/even depths differ by 4.2σ (39104 and 5680 ppm): an eclipsing binary at 1.3958 d?) |
| 0.8125459 d | 17240 | 0.647 | 4.584 | 153 | candidate (inconsistent depths: χ²/dof 5.7) |
| 0.5278132 d | 15300 | 0.521 | 4.509 | 227 | alias (inconsistent depths: χ²/dof 4.8) |
| 0.5129206 d | 12780 | 0.737 | 4.49 | 239 | alias (inconsistent depths: χ²/dof 4.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1643 b subtracted; 64,272 points over 1459.45 d, white noise 250 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.105169 d | 364.1 | 12.8 | 12.72 | 263 | unstable (inconsistent depths: χ²/dof 2.9) |
| 0.8835466 d | 170.9 | 7.27 | 11.19 | 1523 | residue (inconsistent depths: χ²/dof 2.7) |
| 0.7581534 d | 154.5 | 7.23 | 10.91 | 1778 | residue (inconsistent depths: χ²/dof 3.0) |
| 1.058653 d | 177.1 | 7.7 | 10.68 | 1274 | threshold (inconsistent depths: χ²/dof 2.8) |
| 5.301634 d | 376.5 | 7.86 | 10.23 | 255 | residue (inconsistent depths: χ²/dof 4.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

