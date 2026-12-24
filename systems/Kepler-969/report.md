# Kepler-969

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158785055 | 12 | 30 min, 10 min, 2 min | 100,126 | 2458683 to 2460559 |
| Kepler | kplr010657406 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-969 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | 37 | 15.7 | 0.02302 +0.00043 −0.00041 | 89.82 +0.12 −0.13 | 0.175 +0.115 −0.112 | 54.55 +1.23 −1.33 | 4.799 +0.091 −0.086 | 530 +20 −19 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.9 yr; T0 2455620.080654 ± 0.005190, P 34.17268077 ± 4.0e-4 d; χ²ᵣ 13.72, scatter 70.31 min (median error 15.7 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 58680 ± 72100 ms/yr (ΔBIC -5.463).

![O − C of Kepler-969 b](figures/Kepler-969_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-969 b folded, Kepler](figures/Kepler-969_b_kepler_fold.svg)

## Kepler-969 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 166 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 802 | folded (SNR 31.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 852 transits folded at one period: T0 2455693.67871 ± 0.00167, P 1.6829276 ± 0.00000666 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-969 b, Kepler-969 c subtracted; 99,551 points over 1875.84 d, white noise 5130 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.83123 d | 467600 | 0.263 | 88.66 | 0 | threshold (0 transits with data) |
| 89.01067 d | 239500 | 0.263 | 63.67 | 0 | alias (0 transits with data) |
| 68.53771 d | 210200 | 0.263 | 59.88 | 0 | alias (0 transits with data) |
| 80.98931 d | 192000 | 0.263 | 56.87 | 0 | alias (0 transits with data) |
| 53.99259 d | 115100 | 0.263 | 43.78 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-969 b, Kepler-969 c subtracted; 64,502 points over 1459.45 d, white noise 157.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.855372 d | 38.59 | 12 | 19.1 | 733 | threshold (inconsistent depths: χ²/dof 4.7) |
| 0.8039112 d | 34.97 | 6.33 | 19.07 | 1671 | threshold (inconsistent depths: χ²/dof 3.6) |
| 0.8825873 d | 31.88 | 8 | 18.7 | 1528 | threshold (inconsistent depths: χ²/dof 4.0) |
| 1.538908 d | 32.34 | 11.4 | 17.06 | 876 | threshold (inconsistent depths: χ²/dof 4.2) |
| 0.9275515 d | 22.87 | 9.58 | 14.31 | 1461 | alias (inconsistent depths: χ²/dof 3.9; odd/even depths differ by 11.5σ; odd/even depths differ by 11.4σ (42 and 5 ppm): an eclipsing binary at 1.8551 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
