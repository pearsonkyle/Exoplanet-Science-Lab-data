# Kepler-982

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158730203 | 11 | 30 min, 10 min, 2 min | 83,804 | 2458683 to 2460559 |
| Kepler | kplr009763348 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-982 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.14) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 31.6) | — | 0.01608 +0.00033 −0.00035 | 88.16 +0.22 −0.18 | 0.633 +0.040 −0.052 | 19.67 +0.83 −0.74 | 4.875 +0.104 −0.100 | 258 +11 −11 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455696.12792 ± 0.00418, P 15.7737324 ± 0.000156 d, 247 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the amplitude is not measured: K < 6768 m/s, mass < 97.48 M Jup (95%), e held.

![Kepler-982 b folded, Kepler](figures/Kepler-982_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-982 b subtracted; 83,291 points over 1875.84 d, white noise 3316 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.13866 d | 147600 | 0.383 | 58.23 | 1 | residue (1 transit with data) |
| 77.9617 d | 61830 | 0.383 | 37.85 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 34.0σ; another planet's transit or a gap's edge?)) |
| 97.51831 d | 51700 | 0.383 | 35.89 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 38.1σ; another planet's transit or a gap's edge?)) |
| 93.50197 d | 50260 | 0.383 | 35.4 | 1 | residue (1 transit with data) |
| 94.85661 d | 48240 | 0.383 | 34.16 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-982 b subtracted; 65,024 points over 1470.42 d, white noise 108.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.16433 d | 96.11 | 9.66 | 7.452 | 18 | residue |
| 64.19224 d | 80.32 | 9.71 | 6.722 | 21 | candidate (one transit deviates (epoch 9, 5.4σ; another planet's transit or a gap's edge?)) |
| 31.56394 d | 44.58 | 13.9 | 6.493 | 43 | residue (inconsistent depths: χ²/dof 3.9) |
| 5.502503 d | 26.93 | 6.2 | 6.386 | 247 | candidate (inconsistent depths: χ²/dof 1.6) |
| 13.58555 d | 26.74 | 14.7 | 6.087 | 101 | candidate (one transit deviates (epoch 87, 6.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

