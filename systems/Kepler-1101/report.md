# Kepler-1101

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271163971 | 2 | 2 min | 35,619 | 2460507 to 2460559 |
| Kepler | kplr009225395 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1101 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 14.7) | — | 0.02287 +0.00117 −0.00107 | 89.58 +0.14 −0.11 | 0.643 +0.091 −0.164 | 88.03 +12.01 −9.52 | 5.642 +0.168 −0.247 | 523 +55 −48 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 18 transits folded at one period: T0 2455659.51025 ± 0.0045, P 81.3150814 ± 0.000869 d, 470 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1101 b folded, Kepler](figures/Kepler-1101_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1101 b subtracted; 35,456 points over 52.654 d, white noise 28930 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.66636 d | 39000 | 0.747 | 7.644 | 2 | candidate (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (54766 and 23292 ppm): an eclipsing binary at 41.3327 d?) |
| 25.02539 d | 53160 | 0.797 | 7.608 | 1 |  (1 transit with data) |
| 20.24782 d | 36330 | 0.742 | 7.099 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (54797 and 18946 ppm): an eclipsing binary at 40.4956 d?) |
| 13.73577 d | 22700 | 0.932 | 7.066 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 2, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (13395 and 35963 ppm): an eclipsing binary at 27.4715 d?) |
| 14.83938 d | 25640 | 0.73 | 7.06 | 4 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1101 b subtracted; 64,584 points over 1459.45 d, white noise 365.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.60665 d | 217.6 | 0.79 | 6.575 | 0 |  (0 transits with data) |
| 18.51017 d | 190.6 | 1.2 | 6.108 | 31 | candidate |
| 68.94981 d | 220.3 | 2.98 | 5.932 | 19 | candidate |
| 9.022601 d | 132.8 | 1.04 | 5.746 | 15 | candidate |
| 41.96095 d | 194.2 | 2.31 | 5.583 | 29 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

