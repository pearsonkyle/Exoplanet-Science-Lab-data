# Kepler-1592

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138364751 | 4 | 2 min | 73,306 | 2460313 to 2460559 |
| Kepler | kplr003244792 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1592 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 351 | folded (SNR 12.7) | — | 0.01105 +0.00045 −0.00045 | 86.28 +2.04 −1.54 | 0.391 +0.130 −0.208 | 6.01 +0.34 −0.39 | 3.639 +0.133 −0.127 | 122 +10 −10 | ok, 345 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 378 transits folded at one period: T0 2455695.09059 ± 0.00313, P 3.0570934 ± 0.0000227 d, 113 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1592 b folded, Kepler](figures/Kepler-1592_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1592 b subtracted; 72,975 points over 246.345 d, white noise 28590 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.59893 d | 19930 | 7.53 | 13.26 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (8452 and 30391 ppm): an eclipsing binary at 125.1979 d?) |
| 61.96845 d | 21970 | 6.36 | 13.11 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 6.9σ (9837 and 33139 ppm): an eclipsing binary at 123.9369 d?) |
| 46.48259 d | 21930 | 6.36 | 13.09 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 4, -5.1σ; another planet's transit or a gap's edge?)) |
| 46.96523 d | 21820 | 6.28 | 12.91 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, -5.2σ; another planet's transit or a gap's edge?)) |
| 67.86487 d | 19910 | 6.36 | 12.61 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.7σ (8866 and 33139 ppm): an eclipsing binary at 135.7297 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1592 b subtracted; 51,662 points over 1459.45 d, white noise 401.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9569294 d | 79.15 | 0.429 | 5.532 | 0 |  (0 transits with data) |
| 0.9097326 d | 86.86 | 0.322 | 5.372 | 0 |  (0 transits with data) |
| 9.170043 d | 112 | 1.92 | 5.315 | 115 | residue |
| 4.304693 d | 89.14 | 1.3 | 5.111 | 160 | candidate |
| 2.747032 d | 75.81 | 1.11 | 5.01 | 109 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

