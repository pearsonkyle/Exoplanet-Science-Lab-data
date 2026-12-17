# Kepler-710

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63120475 | 2 | 2 min | 36,264 | 2460507 to 2460559 |
| Kepler | kplr007118364 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-710 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 308 | folded (SNR 35.9) | — | 0.01826 +0.00092 −0.00090 | 87.74 +1.17 −0.95 | 0.499 +0.143 −0.238 | 12.58 +1.25 −1.30 | 2.329 +0.143 −0.113 | 334 +35 −32 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 333 transits folded at one period: T0 2455692.10481 ± 0.00185, P 4.3472717 ± 0.000019 d, 371 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-710 b folded, Kepler](figures/Kepler-710_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-710 b subtracted; 36,102 points over 52.6537 d, white noise 27590 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7356672 d | 2638 | 2.22 | 5.615 | 70 | candidate |
| 2.668481 d | 11790 | 0.343 | 5.081 | 18 | alias |
| 14.47071 d | 10320 | 2.27 | 4.952 | 4 | candidate |
| 2.206958 d | 4367 | 1.89 | 4.93 | 23 | alias |
| 7.831852 d | 10920 | 1.08 | 4.811 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-710 b subtracted; 64,563 points over 1459.45 d, white noise 331.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.63171 d | 338.4 | 1.87 | 6.966 | 16 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (569 and 156 ppm): an eclipsing binary at 173.2634 d?) |
| 95.64993 d | 369.1 | 1.9 | 6.862 | 14 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (524 and 199 ppm): an eclipsing binary at 191.2999 d?) |
| 76.44147 d | 288.9 | 2.59 | 6.591 | 14 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 9.9σ; another planet's transit or a gap's edge?)) |
| 72.58674 d | 186.4 | 4.32 | 6.325 | 18 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 1, 9.7σ; another planet's transit or a gap's edge?)) |
| 2.134659 d | 85.84 | 0.379 | 5.087 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

