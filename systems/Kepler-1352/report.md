# Kepler-1352

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290034960 | 11 | 30 min, 10 min, 2 min | 97,237 | 2458683 to 2460559 |
| Kepler | kplr011135308 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1352 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 142 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 721 | folded (SNR 17.8) | — | 0.00638 +0.00026 −0.00028 | 85.28 +1.99 −1.47 | 0.446 +0.116 −0.181 | 5.38 +0.25 −0.26 | 2.422 +0.134 −0.125 | 41 +3 −4 | ok, 715 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 772 transits folded at one period: T0 2455688.24525 ± 0.00202, P 1.8778866 ± 0.00000894 d, 40 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 3150 m/s, mass < 21.42 M Jup (95%), e held.

![Kepler-1352 b folded, Kepler](figures/Kepler-1352_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1352 b subtracted; 96,676 points over 1875.84 d, white noise 4117 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.92. Listed: 86.49266 d (5141 ppm, SNR 9.784, 3 transits); 95.26529 d (6129 ppm, SNR 9.397, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.31871 d | 84950 | 0.348 | 22.54 | 0 |  (0 transits with data) |
| 82.06665 d | 36400 | 0.348 | 15.48 | 1 |  (1 transit with data) |
| 75.06866 d | 6261 | 1.19 | 10.66 | 4 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 34.4; odd/even depths differ by 7.7σ; odd/even depths differ by 7.4σ (11282 and 2533 ppm): an eclipsing binary at 150.1373 d?) |
| 86.49266 d | 5141 | 2.24 | 9.784 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 95.26529 d | 6129 | 2.22 | 9.397 | 2 | candidate (single event: one transit carries 84% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1352 b subtracted; 65,069 points over 1470.42 d, white noise 115.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.87058 d | 31.26 | 0.599 | 5.686 | 0 |  (0 transits with data) |
| 0.8681171 d | 28.55 | 0.191 | 5.359 | 0 |  (0 transits with data) |
| 0.9108527 d | 16.29 | 0.535 | 4.987 | 0 |  (0 transits with data) |
| 1.766882 d | 27.08 | 0.373 | 4.961 | 0 |  (0 transits with data) |
| 0.6015766 d | 11.85 | 0.613 | 4.785 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

