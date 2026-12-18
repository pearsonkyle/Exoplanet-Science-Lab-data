# Kepler-879

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27639443 | 6 | 2 min | 102,170 | 2460313 to 2460584 |
| Kepler | kplr012266636 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-879 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 28.9) | — | 0.02130 +0.00048 −0.00049 | 89.16 +0.10 −0.10 | 0.611 +0.044 −0.054 | 41.68 +1.81 −1.76 | 5.013 +0.103 −0.101 | 454 +21 −21 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455683.02371 ± 0.00427, P 33.3854509 ± 0.000338 d, 417 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-879 b folded, Kepler](figures/Kepler-879_b_kepler_fold.svg)

## Kepler-879 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 220 | not recovered (fold SNR 1.59) | — | — | — | — | — | — | — | not run |
| Kepler | 2072 | not recovered (fold SNR 4.77) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.77; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-879 b, Kepler-879 c subtracted; 100,676 points over 271.472 d, white noise 14180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6156833 d | 6961 | 1.25 | 13.43 | 230 | threshold (secondary eclipse at phase 0.801, 98% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 0.8619813 d | 6944 | 1.39 | 12.28 | 168 | residue (secondary eclipse at phase 0.279, 97% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 0.738802 d | 6851 | 1.22 | 11.96 | 190 | threshold (secondary eclipse at phase 0.173, 99% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 1.354514 d | 8965 | 1.26 | 11.95 | 108 | threshold (secondary eclipse at phase 0.547, 88% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 1.107565 d | 6939 | 1.51 | 11.2 | 128 | threshold (secondary eclipse at phase 0.784, 89% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-879 b, Kepler-879 c subtracted; 64,603 points over 1459.45 d, white noise 255.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.65476 d | 63.29 | 4.66 | 6.989 | 106 | candidate |
| 6.327494 d | 35.38 | 4.13 | 5.216 | 213 | alias (odd/even depths differ by 4.8σ; odd/even depths differ by 4.1σ (13 and 68 ppm): an eclipsing binary at 12.6550 d?) |
| 2.776882 d | 30.23 | 2.39 | 5.134 | 482 | candidate |
| 1.050738 d | 26.43 | 0.94 | 4.569 | 0 |  (0 transits with data) |
| 1.388441 d | 18.87 | 2.24 | 4.39 | 964 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

