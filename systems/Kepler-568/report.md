# Kepler-568

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28361088 | 11 | 30 min, 2 min, 3 min | 157,761 | 2458683 to 2460584 |
| Kepler | kplr010990886 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-568 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 5.64) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | 92 | 3.87 | 0.04510 +0.00088 −0.00077 | 88.41 +0.08 −0.08 | 0.868 +0.012 −0.015 | 31.17 +1.08 −1.14 | 1.574 +0.035 −0.035 | 2034 +81 −69 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.64; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 92 times over 3.9 yr; T0 2455632.452760 ± 0.000275, P 11.02347339 ± 7.2e-6 d; χ²ᵣ 0.8695, scatter 3.774 min (median error 3.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1465 ± 1200 ms/yr (ΔBIC 3.03).

![O − C of Kepler-568 b](figures/Kepler-568_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-568 b folded, Kepler](figures/Kepler-568_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-568 b subtracted; 157,077 points over 1900.97 d, white noise 7783 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6183585 d | 1670 | 0.51 | 13.79 | 371 | threshold (secondary eclipse at phase 0.750, 95% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 0.5153001 d | 1552 | 0.474 | 13.48 | 442 | threshold (secondary eclipse at phase 0.696, 95% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 0.5668292 d | 1749 | 0.404 | 13.36 | 400 | threshold (secondary eclipse at phase 0.371, 93% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 0.7214189 d | 1740 | 0.456 | 12.38 | 308 | threshold (inconsistent depths: χ²/dof 1.5; secondary eclipse at phase 0.496, 83% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 0.7729464 d | 1912 | 0.391 | 12.22 | 292 | threshold (secondary eclipse at phase 0.531, 87% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-568 b subtracted; 51,552 points over 1459.45 d, white noise 255.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.34005 d | 90.42 | 3.49 | 5.994 | 55 | candidate |
| 10.24492 d | 90.28 | 1.65 | 5.617 | 98 | unstable |
| 35.1481 d | 124.3 | 2.79 | 5.417 | 30 | candidate (one transit deviates (epoch 9, -4.4σ; another planet's transit or a gap's edge?)) |
| 9.248414 d | 103.5 | 0.861 | 4.929 | 0 |  (0 transits with data) |
| 32.90187 d | 113.5 | 2.22 | 4.587 | 31 | candidate (one transit deviates (epoch 7, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

