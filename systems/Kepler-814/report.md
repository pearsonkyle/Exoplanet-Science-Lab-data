# Kepler-814

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48450382 | 3 | 2 min | 45,806 | 2460480 to 2460559 |
| Kepler | kplr010963242 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-814 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 21.8) | — | 0.01603 +0.00050 −0.00046 | 84.43 +0.51 −0.47 | 0.802 +0.025 −0.030 | 8.26 +0.50 −0.41 | 3.561 +0.081 −0.076 | 257 +16 −14 | ok, 175 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 187 transits folded at one period: T0 2455693.41933 ± 0.00302, P 6.1470142 ± 0.000044 d, 200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-814 b folded, Kepler](figures/Kepler-814_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-814 b subtracted; 45,553 points over 79.3178 d, white noise 14870 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Listed: 25.96055 d (11520 ppm, SNR 7.831, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.48817 d | 8425 | 4.58 | 7.999 | 2 | alias (single event: one transit carries 80% of the SNR²; odd/even depths differ by 3.1σ (5514 and 11975 ppm): an eclipsing binary at 76.9763 d?) |
| 39.06476 d | 11630 | 5.64 | 7.87 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 25.96055 d | 11520 | 4.53 | 7.831 | 3 | threshold (single event: one transit carries 92% of the SNR²) |
| 21.93032 d | 4694 | 6.44 | 6.684 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (1669 and 6671 ppm): an eclipsing binary at 43.8606 d?) |
| 2.836789 d | 5180 | 0.527 | 5.889 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-814 b subtracted; 51,324 points over 1459.45 d, white noise 286.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.658319 d | 134.5 | 0.462 | 5.526 | 0 |  (0 transits with data) |
| 4.294922 d | 74.04 | 0.933 | 4.966 | 0 |  (0 transits with data) |
| 2.531291 d | 43.66 | 1.45 | 4.698 | 380 | candidate |
| 2.479803 d | 56.05 | 0.847 | 4.68 | 0 |  (0 transits with data) |
| 1.265658 d | 35.94 | 0.907 | 4.356 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

