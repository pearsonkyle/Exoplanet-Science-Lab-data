# Kepler-674

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48528770 | 8 | 2 min | 127,470 | 2459391 to 2460559 |
| Kepler | kplr011853255 | 21 | 29 min, 59 s | 565,680 | 2454965 to 2456424 |

## Kepler-674 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 427 | folded (SNR 36.9) | — | 0.03132 +0.00093 −0.00085 | 84.93 +0.30 −0.29 | 0.847 +0.017 −0.019 | 9.58 +0.39 −0.39 | 1.058 +0.033 −0.030 | 981 +59 −53 | ok, not converged, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 466 transits folded at one period: T0 2455694.64050 ± 0.000886, P 2.2433751 ± 0.00000472 d, 701 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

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

