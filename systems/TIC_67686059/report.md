# TIC 67686059

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 67686059 | 4 | 30 min, 10 min, 3 min | 17,854 | 2458386 to 2461205 |

## TIC 67686059 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 7.33) | — | 0.50446 +0.19199 −0.23586 | 82.52 +1.28 −1.02 | 1.480 +0.200 −0.250 | 11.41 +0.51 −0.56 | 0.782 +0.076 −0.077 | 254476 +230564 −182334 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 31 transits folded at one period: T0 2459795.42390 ± 0.00238, P 3.5216240 ± 0.0000103 d, 912 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 2353 m/s, mass < 16.42 M Jup (95%), e held.

![TIC 67686059 b folded, TESS](figures/TIC_67686059_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 67686059 b subtracted; 17,744 points over 2819.19 d, white noise 1660 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 301. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.43675 d | 316500 | 0.4 | 279.3 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 53, 356.3σ; another planet's transit or a gap's edge?)) |
| 48.77837 d | 316400 | 0.4 | 279.3 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 57, 356.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 425.5σ; odd/even depths differ by 424.5σ (1050271 and 2659 ppm): an eclipsing binary at 97.5567 d?) |
| 47.66987 d | 317000 | 0.4 | 279.3 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 58, 356.2σ; another planet's transit or a gap's edge?)) |
| 33.83023 d | 317100 | 0.4 | 279.2 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 82, 356.2σ; another planet's transit or a gap's edge?)) |
| 34.38475 d | 289700 | 0.527 | 278.2 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 81, 373.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 441.1σ; odd/even depths differ by 455.0σ (1043510 and 2564 ppm): an eclipsing binary at 68.7695 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

