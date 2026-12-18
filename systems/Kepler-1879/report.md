# Kepler-1879

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121944984 | 9 | 30 min, 2 min, 10 min | 117,274 | 2458683 to 2460559 |
| Kepler | kplr006197215 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1879 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | folded (SNR 18.9) | — | 0.02182 +0.00919 −0.00487 | 86.00 +0.19 −0.22 | 0.995 +0.011 −0.008 | 14.29 +0.66 −0.67 | 1.341 +0.082 −0.090 | 476 +486 −189 | ok, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455690.40397 ± 0.00102, P 10.6133929 ± 0.0000256 d, 120 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 2350 m/s, mass < 26.99 M Jup (95%), e held.

![Kepler-1879 b folded, Kepler](figures/Kepler-1879_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1879 b subtracted; 116,708 points over 1875.84 d, white noise 4146 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.035814 d | 133.4 | 6.52 | 5.197 | 227 | alias (inconsistent depths: χ²/dof 1.5) |
| 0.5179493 d | 128.4 | 3.51 | 5.062 | 446 | alias (inconsistent depths: χ²/dof 1.4) |
| 0.4998465 d | 102.3 | 4.87 | 4.895 | 467 | alias (inconsistent depths: χ²/dof 1.3) |
| 2.585188 d | 264.2 | 3.75 | 4.866 | 91 | alias (one transit deviates (epoch 440, 4.4σ; another planet's transit or a gap's edge?)) |
| 4.658377 d | 371.9 | 3.29 | 4.818 | 53 | candidate (one transit deviates (epoch 241, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1879 b subtracted; 65,057 points over 1470.42 d, white noise 97.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.75929 d | 62.78 | 3.05 | 6.507 | 20 | candidate |
| 8.302674 d | 27.58 | 1.69 | 5.899 | 159 | candidate |
| 59.13664 d | 54.01 | 2.99 | 5.858 | 24 | candidate |
| 2.014928 d | 17.55 | 0.935 | 5.682 | 0 |  (0 transits with data) |
| 7.35735 d | 16.33 | 3.83 | 5.585 | 184 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

