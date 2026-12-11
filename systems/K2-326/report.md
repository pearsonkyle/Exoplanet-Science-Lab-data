# K2-326

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422487869 | 3 | 2 min | 40,679 | 2459448 to 2460828 |
| K2 | ktwo246472939 | 1 | 29 min | 3,110 | 2457738 to 2457817 |

## K2-326 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| K2 | 53 | folded (SNR 10.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 63 transits folded at one period: T0 2457777.93121 ± 0.0012, P 1.2546736 ± 0.0000664 d, 1440 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-326 b subtracted; 40,484 points over 1380.44 d, white noise 15630 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.199274 d | 4292 | 0.386 | 5.876 | 48 | unstable |
| 0.5213919 d | 2541 | 0.409 | 5.42 | 109 | alias |
| 1.677931 d | 5798 | 0.232 | 5.301 | 36 | candidate |
| 7.904034 d | 5761 | 1.04 | 5.029 | 8 | candidate |
| 3.950308 d | 5261 | 0.731 | 4.991 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-326 b subtracted; 2,988 points over 78.5805 d, white noise 880.4 ppm; periods 0.5 to 39.29 d; the periodogram's noise floor is SNR 11.8. Listed: 38.06456 d (34040 ppm, SNR 69.24, 2 transits); 24.05801 d (31200 ppm, SNR 54.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.06456 d | 34040 | 4.12 | 69.24 | 2 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, -13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.9σ; odd/even depths differ by 16.9σ (23592 and 40752 ppm): an eclipsing binary at 76.1291 d?) |
| 24.05801 d | 31200 | 1.95 | 54.68 | 2 | threshold (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 1, -18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.2σ; odd/even depths differ by 29.6σ (14286 and 47564 ppm): an eclipsing binary at 48.1160 d?) |
| 30.62341 d | 23700 | 3.86 | 49.61 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -29.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.3σ; odd/even depths differ by 41.6σ (2610 and 41318 ppm): an eclipsing binary at 61.2468 d?) |
| 20.71385 d | 23400 | 3.33 | 47.75 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, -29.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.6σ; odd/even depths differ by 37.6σ (5936 and 42629 ppm): an eclipsing binary at 41.4277 d?) |
| 16.0368 d | 12750 | 4.68 | 43.39 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 49.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.3σ; odd/even depths differ by 3.8σ (11261 and 13774 ppm): an eclipsing binary at 32.0736 d?; odd/even transits offset by 23.0 min (13.1σ): an eccentric eclipsing binary at 32.0736 d?) |

![Periodogram, K2](figures/residual_k2.svg)

