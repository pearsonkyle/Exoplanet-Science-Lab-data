# Kepler-480

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27187218 | 13 | 30 min, 10 min, 3 min, 2 min | 131,123 | 2458683 to 2460584 |
| Kepler | kplr011666881 | 25 | 29 min, 59 s | 594,716 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 4.881 ppt. ZTF g: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-480 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| Kepler | 245 | 238 | 9.36 | 0.01877 +0.00019 −0.00017 | 88.88 +0.78 −0.84 | 0.178 +0.121 −0.125 | 9.09 +0.14 −0.26 | 4.157 +0.023 −0.022 | 352 +7 −6 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

Kepler fit: 119 of 238 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 238 times over 4.0 yr; T0 2455641.584698 ± 0.000424, P 4.91959629 ± 5.3e-6 d; χ²ᵣ 1.277, scatter 11.55 min (median error 9.36 min). No flag.

No period stands out in the O − C.

Period change (not significant): -346.4 ± 993 ms/yr (ΔBIC 5.317).

![O − C of Kepler-480 b](figures/Kepler-480_b_oc.svg)

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 4172 m/s, mass < 41.75 M Jup (95%), e held.

![Kepler-480 b folded, Kepler](figures/Kepler-480_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-480 b subtracted; 130,446 points over 1900.97 d, white noise 4097 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.98. Listed: 0.7306843 d (950.5 ppm, SNR 15.61, 399 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.7701 d | 211000 | 0.393 | 73.69 | 1 | residue (1 transit with data) |
| 69.21899 d | 207600 | 0.393 | 73.05 | 1 | residue (1 transit with data) |
| 54.87315 d | 71400 | 0.393 | 43.48 | 1 | residue (1 transit with data) |
| 76.83808 d | 65080 | 0.393 | 41.86 | 1 | residue (1 transit with data; odd/even depths differ by 60.6σ (4948 and 211377 ppm): an eclipsing binary at 153.6762 d?) |
| 89.21048 d | 62700 | 0.393 | 40.13 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-480 b subtracted; 593,222 points over 1470.42 d, white noise 133.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.91924 d | 20.83 | 4.92 | 7.151 | 245 | residue (inconsistent depths: χ²/dof 1.8) |
| 65.88252 d | 103.6 | 2.48 | 6.386 | 17 | candidate |
| 9.838218 d | 21.57 | 7.03 | 6.24 | 123 | residue (inconsistent depths: χ²/dof 1.7) |
| 1.697993 d | 20.26 | 1.26 | 5.855 | 478 | alias |
| 8.092264 d | 42.7 | 1.34 | 5.803 | 113 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-480 b subtracted; 723,902 points over 5630.8 d, white noise 172.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.6847 d | 116.7 | 1.78 | 6.259 | 23 | alias |
| 28.28323 d | 73.45 | 1.59 | 5.662 | 52 | alias |
| 93.9764 d | 92.87 | 2.37 | 4.976 | 17 | alias |
| 52.64675 d | 61.89 | 2.6 | 4.574 | 30 | candidate |
| 21.19556 d | 45.91 | 1.56 | 4.259 | 76 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

