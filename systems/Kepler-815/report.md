# Kepler-815

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48505882 | 12 | 30 min, 10 min, 2 min | 100,798 | 2458683 to 2460559 |
| Kepler | kplr010585852 | 28 | 29 min, 59 s | 860,450 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 4.586 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.41 mmag (an upper bound).

## Kepler-815 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 21.4) | — | 0.01272 +0.00063 −0.00064 | 81.67 +0.76 −0.80 | 0.764 +0.036 −0.044 | 5.26 +0.24 −0.27 | 8.421 +0.421 −0.432 | 162 +17 −16 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455684.86683 ± 0.0076, P 8.5750831 ± 0.000154 d, 118 ppm in the fold.

Kepler fit: 33 of 129 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 3434 m/s, mass < 42.2 M Jup (95%), e held.

![Kepler-815 b folded, Kepler](figures/Kepler-815_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-815 b subtracted; 100,226 points over 1875.84 d, white noise 4526 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.57852 d | 152900 | 0.992 | 85.75 | 0 | residue (0 transits with data) |
| 91.12022 d | 63920 | 0.992 | 57.2 | 2 | residue (one transit deviates (epoch 11, 15.6σ; another planet's transit or a gap's edge?)) |
| 75.10736 d | 77260 | 1.39 | 56.47 | 1 | residue (1 transit with data) |
| 70.86545 d | 69560 | 0.992 | 54.64 | 1 | residue (1 transit with data) |
| 97.4402 d | 68940 | 0.992 | 54.37 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-815 b subtracted; 857,900 points over 1470.43 d, white noise 604.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.713379 d | 34.34 | 3.13 | 5.237 | 231 | alias |
| 2.098476 d | 26.85 | 2.08 | 5.015 | 512 | candidate |
| 6.195548 d | 26.11 | 6.28 | 4.847 | 172 | candidate |
| 2.401945 d | 29.67 | 1.53 | 4.571 | 438 | alias |
| 1.049267 d | 14.76 | 2.7 | 4.405 | 1029 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-815 b subtracted; 958,428 points over 5605.67 d, white noise 621.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.0134 d | 58.64 | 7.82 | 5.52 | 29 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 25, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (102 and 21 ppm): an eclipsing binary at 104.0268 d?) |
| 25.9126 d | 51.4 | 5.04 | 4.976 | 52 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 51, 6.8σ; another planet's transit or a gap's edge?)) |
| 17.29552 d | 23.56 | 12.7 | 4.716 | 79 | alias |
| 38.61183 d | 36.14 | 10.6 | 4.457 | 41 | alias |
| 17.4726 d | 45.77 | 3.23 | 4.271 | 81 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

