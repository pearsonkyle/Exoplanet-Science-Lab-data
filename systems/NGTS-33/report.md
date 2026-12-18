# NGTS-33

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 97921547 | 8 | 30 min, 10 min, 3 min, 2 min | 82,677 | 2458492 to 2461345 |

## NGTS-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | 67 | 1.67 | 0.11682 +0.00053 −0.00050 | 83.59 +0.15 −0.19 | 0.755 +0.011 −0.010 | 6.75 +0.08 −0.09 | 2.657 +0.015 −0.015 | 13647 +125 −115 | ok, 67 windows |

**All missions on one line:** 67 times over 7.8 yr; T0 2460305.968713 ± 0.000197, P 2.82796925 ± 6.0e-7 d; χ²ᵣ 2.032, scatter 2.493 min (median error 1.67 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 15.772 d, half-amplitude 2.049 ± 0.29 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000871.

![O − C of NGTS-33 b](figures/NGTS-33_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1912 m/s, mass < 19.08 M Jup (95%), e held. The catalogue: K 383 m/s, 3.63 M Jup, e 0.

![NGTS-33 b folded, TESS](figures/NGTS-33_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-33 b subtracted; 82,078 points over 2853.58 d, white noise 1835 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6648365 d | 1032 | 6.44 | 13.4 | 290 | threshold |
| 1.992673 d | 1378 | 6.2 | 10.25 | 97 | alias (secondary eclipse at phase 0.670, 74% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 1.329681 d | 1045 | 6.43 | 9.561 | 146 | alias (secondary eclipse at phase 0.504, 98% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 3.985303 d | 1553 | 6.56 | 8.457 | 50 | alias |
| 2.656843 d | 1130 | 6.23 | 7.165 | 72 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

