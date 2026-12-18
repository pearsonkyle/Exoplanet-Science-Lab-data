# Kepler-1293

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267749620 | 12 | 30 min, 10 min, 2 min | 100,717 | 2458683 to 2460559 |
| Kepler | kplr010916600 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1293 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 240 | folded (SNR 13.3) | — | 0.00737 +0.00030 −0.00030 | 84.93 +0.59 −0.60 | 0.716 +0.043 −0.055 | 8.10 +0.44 −0.45 | 3.755 +0.162 −0.153 | 54 +5 −4 | ok, 238 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 261 transits folded at one period: T0 2455688.80238 ± 0.00325, P 5.5765663 ± 0.0000493 d, 45.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 5264 m/s, mass < 53.53 M Jup (95%), e held.

![Kepler-1293 b folded, Kepler](figures/Kepler-1293_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1293 b subtracted; 100,119 points over 1875.84 d, white noise 4467 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.08457 d | 8287 | 5.2 | 10.74 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (4353 and 12765 ppm): an eclipsing binary at 186.1691 d?) |
| 0.6282322 d | 557.5 | 2.09 | 9.853 | 464 | threshold (secondary eclipse at phase 0.670, 77% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 69.12414 d | 5274 | 5.61 | 9.83 | 4 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |
| 74.28091 d | 4634 | 7.23 | 9.671 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 0.8376419 d | 564.2 | 1.65 | 7.716 | 342 | threshold (one transit deviates (epoch 1353, 11.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1293 b subtracted; 65,056 points over 1470.42 d, white noise 120.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.026633 d | 24.45 | 3.81 | 8.597 | 334 | threshold |
| 2.013322 d | 14.6 | 4.04 | 7.476 | 668 | alias (odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (6 and 24 ppm): an eclipsing binary at 4.0266 d?) |
| 8.053005 d | 29.18 | 3.19 | 6.585 | 164 | alias |
| 10.06608 d | 34.82 | 2.59 | 6.431 | 134 | candidate |
| 1.006619 d | 11.69 | 2.01 | 5.983 | 1329 | alias (odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (20 and 3 ppm): an eclipsing binary at 2.0132 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

