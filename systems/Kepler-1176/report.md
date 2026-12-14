# Kepler-1176

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273582656 | 2 | 2 min | 34,255 | 2460507 to 2460559 |
| Kepler | kplr008973129 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1176 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 17.6) | — | 0.02312 +0.00129 −0.00164 | 88.70 +0.46 −0.39 | 0.809 +0.065 −0.148 | 35.49 +9.36 −5.87 | 3.272 +0.132 −0.147 | 534 +61 −73 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455693.83778 ± 0.0027, P 24.1736863 ± 0.000155 d, 416 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1176 b folded, Kepler](figures/Kepler-1176_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1176 b subtracted; 34,080 points over 52.6542 d, white noise 31690 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.97194 d | 13580 | 3.28 | 7 | 3 | candidate (single event: one transit carries 80% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (22611 and 8498 ppm): an eclipsing binary at 37.9439 d?) |
| 15.86465 d | 12560 | 3.09 | 6.293 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 1, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (23450 and 6930 ppm): an eclipsing binary at 31.7293 d?) |
| 18.55458 d | 14670 | 2.24 | 6.176 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 21.63329 d | 16010 | 1.86 | 6.15 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 13.06233 d | 11950 | 2.27 | 5.75 | 4 | candidate (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1176 b subtracted; 64,594 points over 1459.45 d, white noise 403.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.698841 d | 92.52 | 0.432 | 5.454 | 0 |  (0 transits with data) |
| 6.642512 d | 127.5 | 0.868 | 5.428 | 0 |  (0 transits with data) |
| 11.06768 d | 153.3 | 1.03 | 5.358 | 12 | candidate |
| 4.500836 d | 91.78 | 1.07 | 5.219 | 45 | candidate |
| 13.94667 d | 123.4 | 1.86 | 5.159 | 92 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

