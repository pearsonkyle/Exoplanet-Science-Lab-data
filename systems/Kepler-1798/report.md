# Kepler-1798

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137315414 | 2 | 2 min | 35,961 | 2460313 to 2460367 |
| Kepler | kplr002161536 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1798 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.78) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 17.3) | — | 0.03007 +0.00136 −0.00157 | 88.75 +0.11 −0.09 | 0.798 +0.029 −0.056 | 36.26 +1.43 −1.35 | 2.304 +0.202 −0.096 | 904 +84 −92 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455696.07298 ± 0.00185, P 16.8559787 ± 0.000074 d, 707 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1798 b folded, Kepler](figures/Kepler-1798_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1798 b subtracted; 35,767 points over 54.5766 d, white noise 38860 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.63247 d | 63010 | 3.79 | 15.36 | 1 |  (1 transit with data; odd/even depths differ by 4.2σ (63192 and -2985 ppm): an eclipsing binary at 53.2649 d?) |
| 13.52491 d | 36560 | 5.83 | 13.08 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 2, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 7.9σ (18148 and 60975 ppm): an eclipsing binary at 27.0498 d?; odd/even transits offset by 56.7 min (3.5σ): an eccentric eclipsing binary at 27.0498 d?) |
| 15.03921 d | 51190 | 2.17 | 12.29 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (77538 and 15671 ppm): an eclipsing binary at 30.0784 d?) |
| 13.3054 d | 38330 | 3.55 | 11.9 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 8.8σ (7021 and 64306 ppm): an eclipsing binary at 26.6108 d?) |
| 14.14923 d | 32500 | 2.95 | 11.48 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 9.8σ (69194 and 11749 ppm): an eclipsing binary at 28.2985 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1798 b subtracted; 64,591 points over 1459.45 d, white noise 676.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.36301 d | 345.9 | 2.05 | 6.517 | 49 | candidate |
| 19.49783 d | 358.3 | 1.35 | 6.426 | 49 | candidate |
| 58.84717 d | 315.4 | 5.82 | 6.392 | 20 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 18, 7.5σ; another planet's transit or a gap's edge?)) |
| 17.72248 d | 430.1 | 0.827 | 6.319 | 0 |  (0 transits with data) |
| 14.34524 d | 450.6 | 0.586 | 6.31 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

