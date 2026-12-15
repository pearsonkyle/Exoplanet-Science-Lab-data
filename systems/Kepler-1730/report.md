# Kepler-1730

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351803524 | 3 | 2 min | 46,781 | 2460313 to 2460533 |
| Kepler | kplr007938496 | 16 | 29 min | 60,684 | 2454965 to 2456424 |

## Kepler-1730 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 5.65) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 44.2) | — | 0.03672 +0.00092 −0.00098 | 88.01 +0.22 −0.24 | 0.784 +0.035 −0.039 | 22.55 +1.66 −1.57 | 3.171 +0.071 −0.069 | 1348 +69 −71 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455695.84614 ± 0.00258, P 13.8102138 ± 0.0000845 d, 1140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1730 b folded, Kepler](figures/Kepler-1730_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1730 b subtracted; 46,470 points over 220.277 d, white noise 30950 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.41867 d | 12380 | 5.48 | 9.501 | 6 | unstable |
| 24.64123 d | 16450 | 8.71 | 9.499 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 4.799044 d | 7106 | 5.06 | 7.757 | 13 | alias (inconsistent depths: χ²/dof 4.0) |
| 25.56838 d | 22330 | 1.8 | 7.458 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 7.205367 d | 6838 | 6.29 | 7.438 | 9 | alias (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (11312 and 2730 ppm): an eclipsing binary at 14.4107 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1730 b subtracted; 60,484 points over 1459.45 d, white noise 516.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.039203 d | 143.8 | 1.5 | 5.363 | 153 | candidate |
| 5.113915 d | 124.1 | 1.29 | 5.308 | 151 | candidate |
| 10.55165 d | 213 | 0.865 | 5.299 | 0 |  (0 transits with data) |
| 3.297691 d | 105.9 | 1.12 | 5.231 | 106 | candidate |
| 9.423895 d | 143.5 | 1.58 | 4.934 | 125 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

