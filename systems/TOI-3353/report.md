# TOI-3353

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 391903064 | 44 | 2 min, 30 min | 717,706 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 3.361 d in 44 of 44 sectors; 5-95 % range 50.37 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **3.361 d** (TESS).

## TOI-3353.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 220 | 168 | 16.9 | 0.05076 +0.00003 −0.00001 | 89.86 +0.09 −0.14 | 0.021 +0.022 −0.014 | 8.71 +0.01 −0.01 | 4.309 +0.004 −0.006 | 2577 +3 −1 | ok, 84 windows |

TESS fit: 84 of 168 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: rprs sits at the edge of its prior.

**All missions on one line:** 168 times over 7.4 yr; T0 2459511.598533 ± 0.009010, P 4.66578315 ± 4.8e-5 d; χ²ᵣ 135.4, scatter 173.9 min (median error 16.9 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 11.925 d, half-amplitude 120.7 ± 1.54 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 7.68e-9.

![O − C of TOI-3353.01](figures/TOI-3353.01_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 484.5 m/s, mass < 3.144 M Jup (95%), e held.

![TOI-3353.01 folded, TESS](figures/TOI-3353.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-3353.01, TOI-3353.02 subtracted; 705,408 points over 2720.53 d, white noise 580.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.665824 d | 1577 | 4.79 | 18.74 | 221 | residue (inconsistent depths: χ²/dof 13.1; secondary eclipse at phase 0.863, 80% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 92.73377 d | 5417 | 8.66 | 15.29 | 11 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 37.2; secondary eclipse at phase 0.339, 63% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |
| 9.331697 d | 1795 | 4.03 | 14.55 | 106 | residue (inconsistent depths: χ²/dof 12.4; odd/even depths differ by 3.0σ; secondary eclipse at phase 0.501, 81% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 23.32947 d | 2608 | 5.47 | 14.24 | 46 | residue (inconsistent depths: χ²/dof 13.0; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (3802 and 1817 ppm): an eclipsing binary at 46.6589 d?; secondary eclipse at phase 0.598, 84% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 60.65563 d | 3885 | 6.91 | 13.82 | 18 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 32.0; odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (5597 and 2188 ppm): an eclipsing binary at 121.3113 d?; secondary eclipse at phase 0.529, 88% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

