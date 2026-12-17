# Kepler-894

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158838278 | 3 | 2 min | 46,015 | 2460480 to 2460559 |
| Kepler | kplr010004519 | 14 | 29 min | 54,963 | 2455185 to 2456424 |

## Kepler-894 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 41.1) | — | 0.02390 +0.00038 −0.00038 | 89.74 +0.18 −0.28 | 0.079 +0.083 −0.054 | 17.24 +0.33 −0.28 | 4.422 +0.072 −0.074 | 571 +18 −18 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455804.78754 ± 0.0038, P 9.8031805 ± 0.000104 d, 602 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-894 b folded, Kepler](figures/Kepler-894_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-894 b subtracted; 45,727 points over 79.318 d, white noise 49450 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.37. Listed: 26.97699 d (58600 ppm, SNR 8.717, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.97699 d | 58600 | 1.32 | 8.717 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 12.94131 d | 77400 | 0.521 | 8.322 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 4, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (25439 and 98160 ppm): an eclipsing binary at 25.8826 d?) |
| 22.53306 d | 36080 | 2.48 | 8.151 | 3 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?)) |
| 12.55679 d | 35620 | 1.36 | 7.453 | 4 | candidate (single event: one transit carries 69% of the SNR²; odd/even depths differ by 3.7σ; odd/even depths differ by 4.0σ (68743 and 25446 ppm): an eclipsing binary at 25.1136 d?) |
| 13.48784 d | 34270 | 1.18 | 6.95 | 4 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (11487 and 59232 ppm): an eclipsing binary at 26.9757 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-894 b subtracted; 54,752 points over 1238.54 d, white noise 411.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.875954 d | 172.1 | 0.502 | 5.682 | 0 |  (0 transits with data) |
| 7.008854 d | 181.8 | 0.658 | 5.55 | 0 |  (0 transits with data) |
| 72.79901 d | 335.1 | 1.84 | 5.446 | 15 | candidate |
| 7.54176 d | 105.4 | 1.59 | 4.979 | 149 | candidate |
| 1.742996 d | 118.3 | 0.285 | 4.947 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

