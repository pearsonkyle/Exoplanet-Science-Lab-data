# Kepler-1947

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272180236 | 8 | 30 min, 10 min, 2 min | 84,395 | 2458683 to 2460559 |
| Kepler | kplr006879171 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1947 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 194 | not recovered (fold SNR 5.62) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.62; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1947 b subtracted; 84,013 points over 1875.84 d, white noise 2896 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5959029 d | 473.6 | 1.38 | 7.551 | 326 | threshold |
| 0.7451824 d | 451.5 | 1.87 | 7.267 | 276 | threshold |
| 2.087053 d | 844.9 | 1.43 | 7.166 | 93 | candidate |
| 1.042663 d | 596.2 | 1.34 | 7 | 178 | candidate |
| 5.961603 d | 1795 | 0.767 | 6.822 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1947 b subtracted; 64,997 points over 1470.42 d, white noise 98.87 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.103007 d | 30.77 | 36.9 | 10.57 | 278 | threshold (inconsistent depths: χ²/dof 3.8; odd/even transits offset by -954.5 min (5.3σ): an eccentric eclipsing binary at 10.2060 d?) |
| 15.31326 d | 42.8 | 37.9 | 8.593 | 91 | alias (inconsistent depths: χ²/dof 3.8) |
| 26.39546 d | 90.91 | 10.6 | 7.421 | 54 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 5.0) |
| 5.246035 d | 28.76 | 20.7 | 7.247 | 264 | alias (inconsistent depths: χ²/dof 2.4) |
| 87.44441 d | 149.9 | 10.2 | 6.667 | 17 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 12.7; odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (258 and 66 ppm): an eclipsing binary at 174.8888 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

