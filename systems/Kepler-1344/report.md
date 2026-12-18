# Kepler-1344

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394286 | 4 | 2 min | 63,653 | 2460313 to 2460559 |
| Kepler | kplr010001368 | 8 | 29 min | 29,956 | 2455372 to 2456424 |

## Kepler-1344 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 132 | folded (SNR 30.8) | — | 0.01468 +0.00033 −0.00037 | 88.58 +0.92 −0.81 | 0.270 +0.138 −0.173 | 10.87 +0.38 −0.42 | 3.261 +0.085 −0.067 | 215 +10 −11 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455897.68286 ± 0.00282, P 4.7682921 ± 0.0000443 d, 209 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 21590 m/s, mass < 214.2 M Jup (95%), e held.

![Kepler-1344 b folded, Kepler](figures/Kepler-1344_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1344 b subtracted; 63,289 points over 246.343 d, white noise 9953 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.21599 d | 8200 | 5.41 | 9.118 | 3 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.7σ (2754 and 8465 ppm): an eclipsing binary at 86.4320 d?; secondary eclipse at phase 0.319, 49% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 13.62687 d | 2268 | 8.65 | 7.397 | 6 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 13.8) |
| 21.61472 d | 2950 | 6.55 | 7.148 | 4 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (703 and 3701 ppm): an eclipsing binary at 43.2294 d?) |
| 14.4145 d | 3909 | 4.14 | 6.655 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (1290 and 5255 ppm): an eclipsing binary at 28.8290 d?) |
| 32.66178 d | 4750 | 4.08 | 6.51 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (970 and 8774 ppm): an eclipsing binary at 65.3236 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1344 b subtracted; 29,834 points over 1051.49 d, white noise 174.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.66694 d | 81.94 | 1.31 | 5.002 | 23 | candidate |
| 48.48034 d | 108.3 | 2.42 | 4.381 | 13 | candidate |
| 19.81684 d | 90 | 1.35 | 4.205 | 22 | alias |
| 36.45602 d | 73.45 | 3.09 | 4.128 | 20 | candidate |
| 2.65129 d | 37.15 | 0.887 | 3.895 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

