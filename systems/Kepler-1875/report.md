# Kepler-1875

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27912377 | 4 | 2 min | 67,597 | 2460368 to 2460584 |
| Kepler | kplr011874577 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1875 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 12.8) | — | 0.01578 +0.00064 −0.00063 | 89.73 +0.19 −0.30 | 0.188 +0.187 −0.129 | 37.61 +4.62 −1.75 | 6.971 +0.212 −0.954 | 249 +21 −20 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455704.45550 ± 0.00629, P 34.4583488 ± 0.000515 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1875 b folded, Kepler](figures/Kepler-1875_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1875 b subtracted; 67,281 points over 216.64 d, white noise 29230 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.28. Listed: 29.15854 d (30320 ppm, SNR 7.832, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.95526 d | 40800 | 0.452 | 7.953 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 6, 3.7σ; another planet's transit or a gap's edge?)) |
| 21.18816 d | 48220 | 0.498 | 7.835 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 8, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (24409 and 72542 ppm): an eclipsing binary at 42.3763 d?) |
| 29.15854 d | 30320 | 0.604 | 7.832 | 4 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 6, 4.7σ; another planet's transit or a gap's edge?)) |
| 19.7169 d | 21770 | 0.753 | 6.945 | 5 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 8, 4.9σ; another planet's transit or a gap's edge?)) |
| 15.01731 d | 18700 | 0.634 | 6.595 | 7 | alias (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1875 b subtracted; 64,557 points over 1459.45 d, white noise 381.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.48896 d | 202.7 | 0.97 | 5.771 | 0 |  (0 transits with data) |
| 26.53331 d | 225.2 | 1.19 | 5.539 | 20 | candidate |
| 15.42388 d | 182.1 | 0.925 | 5.402 | 0 |  (0 transits with data) |
| 2.315499 d | 99.82 | 0.448 | 5.352 | 0 |  (0 transits with data) |
| 21.65373 d | 150.1 | 1.9 | 5.341 | 58 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
