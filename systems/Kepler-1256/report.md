# Kepler-1256

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159763320 | 8 | 30 min, 10 min, 2 min | 83,475 | 2458711 to 2460559 |
| Kepler | kplr008559152 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1256 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 16.2) | — | 0.00982 +0.00051 −0.00053 | 88.27 +0.99 −0.94 | 0.560 +0.164 −0.287 | 18.45 +2.80 −2.96 | 4.268 +0.236 −0.119 | 96 +10 −10 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455693.30219 ± 0.00379, P 12.4128034 ± 0.000112 d, 87.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1256 b folded, Kepler](figures/Kepler-1256_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1256 b subtracted; 83,045 points over 1847.82 d, white noise 6660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Listed: 66.95399 d (36860 ppm, SNR 12.75, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.55571 d | 39790 | 0.394 | 13.14 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 7, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 6.0σ (16753 and 53032 ppm): an eclipsing binary at 175.1114 d?) |
| 81.30173 d | 39830 | 0.394 | 13.14 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 8, -4.5σ; another planet's transit or a gap's edge?)) |
| 83.73172 d | 39560 | 0.394 | 13.09 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 12, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.1σ (53035 and 16275 ppm): an eclipsing binary at 167.4634 d?) |
| 66.95399 d | 36860 | 0.434 | 12.75 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 10, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 8.2σ (53046 and 12047 ppm): an eclipsing binary at 133.9080 d?) |
| 57.9679 d | 30820 | 0.471 | 12.04 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 31, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 8.1σ (51412 and 12089 ppm): an eclipsing binary at 115.9358 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1256 b subtracted; 64,582 points over 1459.45 d, white noise 147.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.365437 d | 43.77 | 1.09 | 5.725 | 46 | candidate |
| 86.94416 d | 81.38 | 4.08 | 5.664 | 16 | candidate |
| 8.379068 d | 48.55 | 1.1 | 5.53 | 40 | candidate |
| 3.878786 d | 35.76 | 0.924 | 5.438 | 0 |  (0 transits with data) |
| 11.55631 d | 53.96 | 1.22 | 5.384 | 51 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
