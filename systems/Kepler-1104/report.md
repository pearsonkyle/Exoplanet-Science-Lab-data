# Kepler-1104

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27186509 | 12 | 30 min, 2 min, 3 min | 172,935 | 2458683 to 2460584 |
| Kepler | kplr011460462 | 28 | 29 min, 59 s | 772,668 | 2454954 to 2456391 |

## Kepler-1104 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 21.3) | — | 0.00961 +0.00045 −0.00047 | 84.71 +0.66 −0.58 | 0.886 +0.022 −0.028 | 9.61 +1.03 −0.77 | 1.930 +0.092 −0.055 | 92 +9 −9 | ok, not converged, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455672.32916 ± 0.00164, P 5.0372885 ± 0.0000199 d, 72 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![Kepler-1104 b folded, Kepler](figures/Kepler-1104_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1104 b subtracted; 172,181 points over 1900.97 d, white noise 3877 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.43. Listed: 95.37854 d (40120 ppm, SNR 26.08, 2 transits); 77.50132 d (25510 ppm, SNR 24.08, 2 transits); 58.47538 d (18110 ppm, SNR 23.27, 3 transits); 79.68177 d (14730 ppm, SNR 19.58, 3 transits); 94.54085 d (31620 ppm, SNR 18.12, 2 transits); 87.59813 d (31090 ppm, SNR 17.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.37854 d | 40120 | 2.62 | 26.08 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 92.90653 d | 39380 | 2.58 | 25.34 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?)) |
| 77.50132 d | 25510 | 0.53 | 24.08 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.4σ (14602 and 27107 ppm): an eclipsing binary at 155.0026 d?) |
| 58.47538 d | 18110 | 0.538 | 23.27 | 3 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 31, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.1σ (24702 and 10508 ppm): an eclipsing binary at 116.9508 d?) |
| 79.68177 d | 14730 | 0.488 | 19.58 | 3 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 9, -11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.8σ (13996 and 31645 ppm): an eclipsing binary at 159.3635 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1104 b subtracted; 769,688 points over 1437.39 d, white noise 79.25 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.439057 d | 5.375 | 13.3 | 6.208 | 869 | candidate |
| 32.56083 d | 39.21 | 4.42 | 5.995 | 37 | candidate |
| 1.411024 d | 5.691 | 10.6 | 5.904 | 886 | alias |
| 4.468072 d | 12.59 | 5.94 | 5.697 | 273 | alias |
| 2.878851 d | 11.63 | 3.63 | 5.595 | 428 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

