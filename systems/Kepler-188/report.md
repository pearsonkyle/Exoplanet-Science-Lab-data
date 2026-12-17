# Kepler-188

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123235018 | 1 | 2 min | 15,721 | 2460313 to 2460340 |
| Kepler | kplr008344004 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-188 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 653 | folded (SNR 25.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 696 transits folded at one period: T0 2455694.05263 ± 0.00155, P 2.0619053 ± 0.00000761 d, 190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-188 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 226 | folded (SNR 63.8) | — | 0.02324 +0.00041 −0.00041 | 88.97 +0.69 −0.59 | 0.243 +0.127 −0.161 | 13.52 +0.37 −0.53 | 3.365 +0.045 −0.040 | 540 +19 −19 | ok, 220 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 241 transits folded at one period: T0 2455695.10569 ± 0.0028, P 5.9965430 ± 0.0000399 d, 608 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-188 c folded, Kepler](figures/Kepler-188_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-188 b, Kepler-188 c subtracted; 15,621 points over 26.6654 d, white noise 29450 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.229564 d | 8644 | 0.653 | 4.899 | 18 | alias |
| 0.9382909 d | 9693 | 0.356 | 4.559 | 23 | alias |
| 5.050209 d | 15220 | 1.28 | 4.549 | 3 | candidate |
| 1.701336 d | 6752 | 1.14 | 4.361 | 14 | candidate |
| 0.851372 d | 7377 | 0.494 | 4.301 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-188 b, Kepler-188 c subtracted; 64,601 points over 1459.45 d, white noise 317.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.13859 d | 185.1 | 1.99 | 5.811 | 31 | candidate |
| 23.99074 d | 119.2 | 2.33 | 5.301 | 55 | residue |
| 5.997641 d | 55.47 | 2.49 | 5.147 | 224 | residue |
| 0.8680632 d | 48.87 | 0.459 | 5.109 | 0 |  (0 transits with data) |
| 1.781485 d | 53.01 | 0.676 | 4.717 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

