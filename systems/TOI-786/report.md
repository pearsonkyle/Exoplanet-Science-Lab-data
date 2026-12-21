# TOI-786

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 375059587 | 43 | 2 min | 709,358 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 0.8253 ppt. ZTF: none (south of its sky, or too bright).

## TOI-786 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | folded (SNR 25.9) | — | 0.01701 +0.00033 −0.00033 | 89.32 +0.45 −0.48 | 0.236 +0.148 −0.154 | 19.84 +0.49 −0.93 | 4.824 +0.035 −0.042 | 289 +11 −11 | ok, 81 windows |

TESS: too shallow to time transit by transit; all 102 transits folded at one period: T0 2459682.44902 ± 0.00428, P 12.6693866 ± 0.000069 d, 255 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.930 +0.104 −0.118 g/cm³, every a/R★ from it): Rp/R★ 0.01611 +0.00069 −0.00071, i 89.26 +0.49 −0.53°, b 0.259 +0.165 −0.171, a/R★ 19.91 +0.72 −0.88.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 506.7 m/s, mass < 6.179 M Jup (95%), e held.

![TOI-786 b folded, TESS](figures/TOI-786_b_tess_fold.svg)

## TOI-786 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | folded (SNR 16.3) | — | 0.01698 +0.00046 −0.00049 | 89.35 +0.20 −0.16 | 0.468 +0.086 −0.128 | 41.52 +2.26 −2.03 | 6.416 +0.128 −0.163 | 288 +16 −16 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 37 transits folded at one period: T0 2459698.39547 ± 0.00571, P 38.5540478 ± 0.00028 d, 244 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.930 +0.104 −0.118 g/cm³, every a/R★ from it): Rp/R★ 0.01710 +0.00088 −0.00090, i 89.19 +0.14 −0.13°, b 0.589 +0.071 −0.087, a/R★ 41.81 +1.50 −1.85.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 322.5 m/s, mass < 5.632 M Jup (95%), e held.

![TOI-786 c folded, TESS](figures/TOI-786_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-786 b, TOI-786 c subtracted; 706,249 points over 2720.54 d, white noise 909.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.09054 d | 651.5 | 0.561 | 7.202 | 9 | threshold (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 31, 6.6σ; another planet's transit or a gap's edge?)) |
| 75.18555 d | 309.8 | 1.47 | 6.61 | 12 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (469 and 173 ppm): an eclipsing binary at 150.3711 d?) |
| 62.04779 d | 159.8 | 3.05 | 6.124 | 18 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 41, 5.5σ; another planet's transit or a gap's edge?)) |
| 48.35845 d | 127.6 | 2.62 | 5.014 | 22 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 38, 5.3σ; another planet's transit or a gap's edge?)) |
| 74.33254 d | 164 | 3.56 | 5.008 | 10 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 34, 8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

