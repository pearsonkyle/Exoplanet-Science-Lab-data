# Kepler-1827

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137555923 | 9 | 30 min, 10 min, 2 min | 89,403 | 2458683 to 2460559 |
| Kepler | kplr005534941 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1827 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 367 | folded (SNR 24.1) | — | 0.00727 +0.00020 −0.00019 | 86.75 +1.83 −1.55 | 0.292 +0.123 −0.162 | 5.10 +0.16 −0.20 | 5.366 +0.142 −0.146 | 53 +3 −3 | ok, 367 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 392 transits folded at one period: T0 2455687.78399 ± 0.00469, P 3.7006502 ± 0.0000409 d, 52.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1827 b folded, Kepler](figures/Kepler-1827_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1827 b subtracted; 88,980 points over 1875.84 d, white noise 3025 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.35786 d | 250800 | 0.4 | 141.7 | 0 | threshold (0 transits with data) |
| 75.48616 d | 145800 | 0.4 | 109.1 | 2 | alias (one transit deviates (epoch 10, 42.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 84.0σ (354039 and 86332 ppm): an eclipsing binary at 150.9723 d?; odd/even transits offset by -0.9 min (14.4σ): an eccentric eclipsing binary at 150.9723 d?) |
| 53.91861 d | 94480 | 0.4 | 87.58 | 2 | alias (odd/even depths differ by 22.9σ (127462 and 76564 ppm): an eclipsing binary at 107.8372 d?; odd/even transits offset by -0.2 min (3.8σ): an eccentric eclipsing binary at 107.8372 d?) |
| 62.90631 d | 94410 | 0.4 | 85.39 | 2 | alias (odd/even depths differ by 61.5σ (-159 and 143353 ppm): an eclipsing binary at 125.8126 d?) |
| 37.74313 d | 77060 | 0.4 | 79.6 | 4 | alias (one transit deviates (epoch 20, 62.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.4σ; odd/even depths differ by 75.9σ (2279 and 147492 ppm): an eclipsing binary at 75.4863 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1827 b subtracted; 65,067 points over 1470.42 d, white noise 120.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6951536 d | 19.54 | 1.3 | 9.591 | 1198 | threshold |
| 1.158555 d | 18.97 | 1.66 | 8.066 | 1132 | threshold |
| 0.9268846 d | 18.69 | 1.13 | 7.438 | 416 | threshold |
| 1.622039 d | 29.04 | 0.814 | 7.404 | 0 | threshold (0 transits with data) |
| 3.475633 d | 29.1 | 1.72 | 7.317 | 386 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)
