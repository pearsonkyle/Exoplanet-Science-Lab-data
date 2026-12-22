# TOI-4507

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 179582003 | 43 | 30 min, 2 min | 712,234 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 2.097 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4507 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 2.02 | 0.07434 +0.00050 −0.00051 | 89.81 +0.05 −0.04 | 0.333 +0.066 −0.090 | 94.16 +2.53 −2.51 | 9.345 +0.042 −0.040 | 5527 +74 −76 | ok, 11 windows |

**All missions on one line:** 11 times over 6.9 yr; T0 2459773.861442 ± 0.000655, P 104.61631174 ± 8.2e-5 d; χ²ᵣ 2.435, scatter 3.001 min (median error 2.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4538 ± 7480 ms/yr (ΔBIC 1.502).

![O − C of TOI-4507 b](figures/TOI-4507_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: HARPS post-2015, 23; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 8.73 m/s, mass < 0.1857 M Jup (95%), e 0.099 +0.290 −0.075 (consistent with zero: under 0.586 at 95%). The catalogue: K 3 m/s, 0.06292704 M Jup, e 0.09.

![TOI-4507 b folded, TESS](figures/TOI-4507_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4507 b subtracted; 709,323 points over 2720.49 d, white noise 1327 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.69503 d | 144.1 | 3.72 | 16.97 | 615 | variability (odd/even transits offset by 102.9 min (3.2σ): an eccentric eclipsing binary at 3.3901 d?) |
| 3.390067 d | 149 | 4.67 | 13.67 | 309 | alias (secondary eclipse at phase 0.507, 90% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 5.085097 d | 146.8 | 5.34 | 11.8 | 206 | alias (secondary eclipse at phase 0.678, 95% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 0.8475433 d | 76.45 | 2.97 | 11.8 | 1222 | alias (odd/even depths differ by 8.3σ; odd/even depths differ by 8.8σ (143 and 29 ppm): an eclipsing binary at 1.6951 d?) |
| 6.780048 d | 154.5 | 5.87 | 11.44 | 162 | alias (secondary eclipse at phase 0.752, 90% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

