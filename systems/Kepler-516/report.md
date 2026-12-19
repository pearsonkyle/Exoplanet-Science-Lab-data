# Kepler-516

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184085929 | 8 | 30 min, 2 min | 129,100 | 2458683 to 2460559 |
| Kepler | kplr003662838 | 29 | 29 min, 59 s | 1,030,876 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.934 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-516 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 5.16) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | 35 | 3.79 | 0.02607 +0.00021 −0.00016 | 89.50 +0.33 −0.40 | 0.188 +0.139 −0.124 | 21.60 +0.33 −0.79 | 8.875 +0.029 −0.028 | 679 +11 −8 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 35 times over 3.9 yr; T0 2455827.202862 ± 0.000672, P 24.85457837 ± 4.7e-5 d; χ²ᵣ 2.4, scatter 7.525 min (median error 3.79 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -16940 ± 7250 ms/yr (ΔBIC -9.565).

![O − C of Kepler-516 b](figures/Kepler-516_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 2233 m/s, mass < 42.32 M Jup (95%), e held.

![Kepler-516 b folded, Kepler](figures/Kepler-516_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-516 b subtracted; 128,580 points over 1875.84 d, white noise 3020 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.59733 d | 13810 | 4.51 | 21.1 | 2 | alias (single event: one transit carries 100% of the SNR²) |
| 99.86455 d | 3990 | 4.22 | 13.5 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.0σ; odd/even depths differ by 17.0σ (1521 and 14136 ppm): an eclipsing binary at 199.7291 d?) |
| 64.61824 d | 3990 | 4.22 | 13.5 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.0σ; odd/even depths differ by 17.0σ (1521 and 14136 ppm): an eclipsing binary at 129.2365 d?) |
| 54.92609 d | 3981 | 4.22 | 13.48 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.2σ; another planet's transit or a gap's edge?)) |
| 78.46585 d | 3982 | 4.22 | 13.48 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-516 b subtracted; 1,027,557 points over 1437.39 d, white noise 368.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.831485 d | 67.86 | 18.5 | 24.95 | 548 | threshold |
| 5.494492 d | 89.71 | 18 | 18.65 | 181 | alias (secondary eclipse at phase 0.706, 77% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 3.662875 d | 69.47 | 18.7 | 18.13 | 274 | alias (secondary eclipse at phase 0.530, 92% of the transit's depth (SNR 16.8): a companion that bright is a star (eclipsing binary)) |
| 10.98825 d | 94.01 | 17.6 | 13.88 | 92 | alias (secondary eclipse at phase 0.501, 91% of the transit's depth (SNR 12.2): a companion that bright is a star (eclipsing binary)) |
| 7.325899 d | 74.12 | 18.1 | 13.41 | 136 | alias (secondary eclipse at phase 0.498, 91% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-516 b subtracted; 1,156,575 points over 5605.67 d, white noise 373.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.831227 d | 82.34 | 6.58 | 20.72 | 650 | variability (secondary eclipse at phase 0.774, 41% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 5.494259 d | 108 | 9.4 | 17.72 | 216 | threshold (secondary eclipse at phase 0.701, 81% of the transit's depth (SNR 14.5): a companion that bright is a star (eclipsing binary)) |
| 3.662283 d | 82.3 | 8.23 | 15.58 | 324 | alias (secondary eclipse at phase 0.515, 96% of the transit's depth (SNR 15.0): a companion that bright is a star (eclipsing binary)) |
| 10.9875 d | 107.1 | 11.8 | 14.18 | 109 | alias (secondary eclipse at phase 0.500, 89% of the transit's depth (SNR 12.2): a companion that bright is a star (eclipsing binary)) |
| 7.325485 d | 87.39 | 10.3 | 13.06 | 166 | alias (secondary eclipse at phase 0.754, 94% of the transit's depth (SNR 12.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

