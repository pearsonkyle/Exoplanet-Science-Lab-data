# TOI-216

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 55652896 | 43 | 2 min | 662,475 | 2458327 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 2.367 ppt. ZTF: none (south of its sky, or too bright).

## TOI-216.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 26 | 1.13 | 0.12171 +0.00069 −0.00063 | 89.81 +0.09 −0.08 | 0.179 +0.072 −0.087 | 53.50 +0.52 −0.78 | 5.462 +0.020 −0.017 | 14813 +168 −153 | ok, 26 windows |

**All missions on one line:** 26 times over 7.1 yr; T0 2459366.593940 ± 0.037400, P 34.50082102 ± 1.6e-3 d; χ²ᵣ 57470, scatter 268.1 min (median error 1.13 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1442.9 d, half-amplitude 537.1 ± 0.587 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.39e-29.

![O − C of TOI-216.01](figures/TOI-216.01_oc.svg)

**Transits and velocities in one fit** (12 velocities: HARPS post-2015, 12; left out as too coarse for this planet: Gaia RVS): K 66.94 +7.78 −10.46 m/s, mass 0.8877 +0.1003 −0.1395 M Jup (282.1 M⊕), e 0.151 +0.028 −0.037, ω 160.6 +10.7 −14.4°.

![TOI-216.01 folded, TESS](figures/TOI-216.01_tess_fold.svg)

## TOI-216.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | not recovered (fold SNR 5.68) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.68; 7.1 and above the same search at other phases are needed).

TESS: the catalogue's period ran the transits more than a fifth of an orbit off; the times are counted on a line through the transits found.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-216.01, TOI-216.02 subtracted; 658,478 points over 2718.52 d, white noise 2251 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.04. Listed: 11.3839 d (489.6 ppm, SNR 15.11, 78 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.37046 d | 1017 | 2.78 | 26.58 | 55 | residue (inconsistent depths: χ²/dof 65.2; odd/even depths differ by 6.8σ; odd/even depths differ by 6.4σ (818 and 1308 ppm): an eclipsing binary at 34.7409 d?; odd/even transits offset by -46.2 min (7.1σ): an eccentric eclipsing binary at 34.7409 d?) |
| 69.49555 d | 2106 | 2.39 | 23.15 | 11 | residue (inconsistent depths: χ²/dof 117.3; odd/even transits offset by 24.6 min (6.0σ): an eccentric eclipsing binary at 138.9911 d?; secondary eclipse at phase 0.749, 55% of the transit's depth (SNR 14.4): a companion that bright is a star (eclipsing binary)) |
| 17.0746 d | 888.7 | 2.77 | 22.77 | 52 | residue (inconsistent depths: χ²/dof 46.0; odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (696 and 1057 ppm): an eclipsing binary at 34.1492 d?; secondary eclipse at phase 0.251, 45% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 52.11109 d | 1258 | 3.01 | 20.65 | 20 | alias (inconsistent depths: χ²/dof 80.2; odd/even depths differ by 3.5σ; odd/even transits offset by -60.6 min (10.1σ): an eccentric eclipsing binary at 104.2222 d?; secondary eclipse at phase 0.667, 62% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 8.536721 d | 528.7 | 2.59 | 18.84 | 107 | alias (inconsistent depths: χ²/dof 30.3; odd/even depths differ by 13.2σ; odd/even depths differ by 13.1σ (906 and 173 ppm): an eclipsing binary at 17.0734 d?; secondary eclipse at phase 0.490, 38% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

