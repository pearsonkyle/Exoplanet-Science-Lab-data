# Kepler-1984

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137089954 | 3 | 2 min | 56,002 | 2459391 to 2460533 |
| Kepler | kplr005531953 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1984 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 672 | folded (SNR 14.4) | — | 0.19822 +0.15287 −0.12225 | 84.16 +0.85 −1.08 | 1.189 +0.160 −0.138 | 11.69 +1.44 −1.15 | 0.289 +0.044 −0.048 | 39290 +83976 −33519 | ok, 138 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 722 transits folded at one period: T0 2455694.07359 ± 0.00126, P 1.9928141 ± 0.00000596 d, 234 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1984 b folded, Kepler](figures/Kepler-1984_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1984 b subtracted; 55,820 points over 1142.48 d, white noise 33130 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.704007 d | 16750 | 0.322 | 6.235 | 20 | candidate |
| 1.564904 d | 7497 | 0.578 | 5.896 | 50 | unstable |
| 1.065994 d | 9658 | 0.228 | 5.735 | 72 | candidate |
| 2.221586 d | 11280 | 0.339 | 5.703 | 35 | unstable |
| 0.5690794 d | 8604 | 0.143 | 5.57 | 136 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1984 b subtracted; 64,581 points over 1459.45 d, white noise 581.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.939066 d | 467.8 | 2.24 | 19.23 | 192 | threshold |
| 13.87829 d | 520.9 | 2.03 | 13.96 | 94 | alias (secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 3.46959 d | 223.6 | 2.18 | 12.76 | 382 | alias (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 14.1σ; odd/even depths differ by 14.0σ (469 and -21 ppm): an eclipsing binary at 6.9392 d?) |
| 20.81726 d | 509.7 | 2.34 | 12.7 | 67 | alias (secondary eclipse at phase 0.334, 85% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 34.69493 d | 630.4 | 2 | 10.86 | 39 | alias (secondary eclipse at phase 0.400, 82% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

