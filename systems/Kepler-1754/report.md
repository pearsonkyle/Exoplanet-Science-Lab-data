# Kepler-1754

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27532561 | 4 | 2 min | 67,693 | 2460368 to 2460584 |
| Kepler | kplr011821363 | 9 | 29 min | 30,542 | 2454965 to 2456424 |

## Kepler-1754 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 16.4) | — | 0.02426 +0.00096 −0.00096 | 89.10 +0.55 −0.46 | 0.328 +0.149 −0.198 | 20.94 +0.82 −1.05 | 2.909 +0.083 −0.143 | 588 +48 −46 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455690.93256 ± 0.00233, P 8.1959467 ± 0.0000453 d, 608 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1754 b folded, Kepler](figures/Kepler-1754_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1754 b subtracted; 67,352 points over 216.64 d, white noise 47830 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.468307 d | 10310 | 1.24 | 6.097 | 28 | candidate |
| 1.448737 d | 10950 | 0.393 | 5.578 | 65 | candidate |
| 0.6935994 d | 7228 | 0.43 | 5.53 | 135 | candidate |
| 6.547321 d | 16620 | 0.649 | 5.362 | 15 | candidate |
| 4.209122 d | 13480 | 0.609 | 5.2 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1754 b subtracted; 30,439 points over 1459.45 d, white noise 656.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.95639 d | 827 | 0.405 | 5.56 | 0 |  (0 transits with data) |
| 9.707177 d | 412.7 | 0.682 | 5.158 | 0 |  (0 transits with data) |
| 10.04002 d | 393.6 | 0.644 | 4.726 | 0 |  (0 transits with data) |
| 9.235377 d | 331.7 | 0.857 | 4.709 | 0 |  (0 transits with data) |
| 38.75167 d | 625.2 | 0.997 | 4.537 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

