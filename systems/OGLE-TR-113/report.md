# OGLE-TR-113

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 915110182 | 4 | 2 min | 70,562 | 2460014 to 2461074 |

## OGLE-TR-113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | folded (SNR 22.9) | — | 0.21351 +0.00578 −0.00552 | 88.86 +0.78 −1.10 | 0.125 +0.122 −0.085 | 6.32 +0.11 −0.11 | 2.095 +0.035 −0.037 | 45586 +2499 −2328 | ok, 69 windows |

TESS: too shallow to time transit by transit; all 77 transits folded at one period: T0 2460543.90729 ± 0.00154, P 1.4324735 ± 0.00000722 d, 47700 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (15 velocities: MIKE · Konacki 2004, 7; UVES · Bouchy 2004, 8): K 277.80 +37.00 −43.90 m/s, mass 1.3050 +0.1650 −0.2150 M Jup (414.7 M⊕), e 0.082 +0.075 −0.056 (consistent with zero: under 0.216 at 95%). The catalogue: K 294 m/s, 1.26 M Jup, e 0.

![OGLE-TR-113 b folded, TESS](figures/OGLE-TR-113_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-113 b subtracted; 70,270 points over 1059.37 d, white noise 104900 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.31. Listed: 4.521174 d (44750 ppm, SNR 13.51, 21 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.521174 d | 44750 | 2.12 | 13.51 | 21 | threshold |
| 9.042384 d | 48170 | 2.1 | 10.47 | 11 | alias (secondary eclipse at phase 0.501, 80% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 2.260604 d | 20410 | 2.58 | 9.94 | 44 | alias (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 9.3σ; odd/even depths differ by 9.1σ (40473 and 3110 ppm): an eclipsing binary at 4.5212 d?) |
| 13.56365 d | 51130 | 2.43 | 9.55 | 7 | alias (secondary eclipse at phase 0.665, 76% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 18.08455 d | 52690 | 2 | 8.4 | 6 | alias (secondary eclipse at phase 0.751, 86% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

