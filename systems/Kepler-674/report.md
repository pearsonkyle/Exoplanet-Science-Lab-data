# Kepler-674

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48528770 | 8 | 2 min | 127,470 | 2459391 to 2460559 |
| Kepler | kplr011853255 | 21 | 29 min, 59 s | 565,680 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 16.37 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.206 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 3.083 mmag (an upper bound).

## Kepler-674 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 427 | folded (SNR 36.7) | — | 0.03021 +0.00074 −0.00073 | 84.98 +0.28 −0.30 | 0.841 +0.017 −0.019 | 9.61 +0.38 −0.37 | 1.066 +0.027 −0.028 | 913 +45 −44 | ok, 422 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 466 transits folded at one period: T0 2455694.64050 ± 0.000886, P 2.2433751 ± 0.00000472 d, 701 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-674 b folded, Kepler](figures/Kepler-674_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-674 b subtracted; 126,856 points over 1168.55 d, white noise 16720 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.55522 d | 15640 | 0.735 | 6.618 | 3 | candidate |
| 96.41568 d | 9162 | 3.12 | 6.519 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 20.32916 d | 9171 | 0.638 | 6.242 | 9 | candidate |
| 17.04215 d | 5887 | 0.666 | 5.418 | 15 | candidate |
| 14.3902 d | 3304 | 2.54 | 5.301 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-674 b subtracted; 564,512 points over 1459.45 d, white noise 535.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.34535 d | 317.7 | 4.02 | 6.899 | 16 | candidate |
| 43.50357 d | 484.4 | 1.17 | 6.49 | 13 | candidate (one transit deviates (epoch 20, 3.6σ; another planet's transit or a gap's edge?)) |
| 1.036246 d | 109.3 | 0.451 | 5.779 | 356 | candidate (one transit deviates (epoch 836, 4.8σ; another planet's transit or a gap's edge?)) |
| 1.910145 d | 106.9 | 0.829 | 5.637 | 193 | alias (inconsistent depths: χ²/dof 1.6) |
| 0.5107214 d | 95.24 | 0.268 | 5.473 | 716 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-674 b subtracted; 691,553 points over 5594.69 d, white noise 2478 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.34648 d | 326.5 | 4.02 | 7.111 | 19 | candidate |
| 29.60038 d | 348.3 | 1.49 | 6.413 | 41 | candidate |
| 43.50568 d | 328 | 2.34 | 6.354 | 26 | alias |
| 36.78659 d | 283.4 | 2.22 | 5.502 | 30 | alias |
| 17.03961 d | 218.4 | 1.35 | 4.957 | 55 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

