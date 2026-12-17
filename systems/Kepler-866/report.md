# Kepler-866

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159307214 | 1 | 2 min | 14,534 | 2460480 to 2460506 |
| Kepler | kplr007439316 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-866 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 518 | folded (SNR 26.6) | — | 0.02081 +0.00120 −0.00099 | 88.96 +0.74 −1.52 | 0.183 +0.280 −0.128 | 10.09 +0.59 −0.36 | 1.979 +0.091 −0.248 | 433 +52 −40 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 549 transits folded at one period: T0 2455694.56805 ± 0.0016, P 2.6170249 ± 0.00000992 d, 410 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-866 b folded, Kepler](figures/Kepler-866_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-866 b subtracted; 14,418 points over 26.4088 d, white noise 49250 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.29922 d | 29060 | 2.99 | 6.788 | 3 | candidate (single event: one transit carries 79% of the SNR²) |
| 8.109655 d | 32820 | 2.07 | 6.772 | 3 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 1, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.7σ (1977 and 50595 ppm): an eclipsing binary at 16.2193 d?) |
| 3.24915 d | 15340 | 3.04 | 5.543 | 7 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 1, 4.2σ; another planet's transit or a gap's edge?)) |
| 2.705887 d | 14930 | 2.54 | 5.429 | 8 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 7.2; odd/even depths differ by 4.2σ; odd/even depths differ by 3.7σ (2628 and 23899 ppm): an eclipsing binary at 5.4118 d?) |
| 0.6369058 d | 7512 | 2.4 | 5.273 | 34 | candidate (one transit deviates (epoch 9, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-866 b subtracted; 64,569 points over 1459.45 d, white noise 597.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.61107 d | 473.4 | 2.23 | 5.856 | 16 | candidate |
| 29.74211 d | 340.4 | 1.47 | 5.806 | 42 | candidate |
| 7.278309 d | 187.7 | 0.996 | 5.466 | 7 | candidate |
| 1.448843 d | 119.1 | 0.475 | 5.238 | 0 |  (0 transits with data) |
| 1.283448 d | 152.8 | 0.253 | 5.223 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

