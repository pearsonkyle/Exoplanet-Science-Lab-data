# Kepler-326

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270956861 | 8 | 30 min, 10 min, 2 min | 81,477 | 2458683 to 2460559 |
| Kepler | kplr009471268 | 27 | 29 min, 59 s | 680,355 | 2454965 to 2456424 |

## Kepler-326 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 557 | folded (SNR 34.8) | — | 0.02843 +0.00093 −0.00032 | 82.76 +0.26 −0.24 | 0.963 +0.009 −0.007 | 7.65 +0.26 −0.22 | 0.812 +0.047 −0.060 | 808 +54 −18 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 593 transits folded at one period: T0 2455694.87194 ± 0.00155, P 2.2482843 ± 0.00000829 d, 220 ppm in the fold.

Kepler fit: 93 of 277 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-326 b folded, Kepler](figures/Kepler-326_b_kepler_fold.svg)

## Kepler-326 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 27.6) | — | 0.01594 +0.00072 −0.00069 | 87.96 +0.80 −0.54 | 0.509 +0.094 −0.179 | 14.32 +1.05 −0.96 | 2.166 +0.076 −0.077 | 254 +23 −21 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 294 transits folded at one period: T0 2455695.35253 ± 0.00156, P 4.5803554 ± 0.000017 d, 265 ppm in the fold.

Kepler fit: 81 of 162 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-326 c folded, Kepler](figures/Kepler-326_c_kepler_fold.svg)

## Kepler-326 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.78) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 15.4) | — | 0.01562 +0.00094 −0.00100 | 87.37 +0.26 −0.25 | 0.841 +0.031 −0.038 | 18.28 +1.38 −1.05 | 1.601 +0.111 −0.087 | 244 +30 −30 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455693.67580 ± 0.00108, P 6.7669626 ± 0.0000173 d, 203 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-326 d folded, Kepler](figures/Kepler-326_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-326 b, Kepler-326 c, Kepler-326 d subtracted; 81,055 points over 1875.84 d, white noise 7479 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.98634 d | 6312 | 4 | 7.962 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 8, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (4716 and 11334 ppm): an eclipsing binary at 165.9727 d?) |
| 91.2785 d | 7495 | 2.21 | 7.775 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 97.82682 d | 9064 | 4 | 7.751 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 99.63064 d | 11890 | 3.35 | 7.703 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 61.8142 d | 5373 | 4.35 | 7.69 | 3 | candidate (odd/even depths differ by 3.1σ (10550 and 4522 ppm): an eclipsing binary at 123.6284 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-326 b, Kepler-326 c, Kepler-326 d subtracted; 678,382 points over 1459.46 d, white noise 161.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.006792 d | 48.31 | 8.17 | 15.89 | 1251 | threshold (inconsistent depths: χ²/dof 3.5) |
| 67.44904 d | 365.1 | 6.2 | 14.07 | 20 | threshold (inconsistent depths: χ²/dof 17.7; secondary eclipse at phase 0.134, 101% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 29.19845 d | 202.6 | 9.07 | 13.17 | 44 | residue (inconsistent depths: χ²/dof 8.0; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (158 and 254 ppm): an eclipsing binary at 58.3969 d?; secondary eclipse at phase 0.308, 75% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 1.823972 d | 47.83 | 9.94 | 12.89 | 693 | threshold (inconsistent depths: χ²/dof 3.3) |
| 0.6953894 d | 33.05 | 7.27 | 12.58 | 1812 | residue (inconsistent depths: χ²/dof 3.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

