# Kepler-1243

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270782121 | 4 | 2 min | 74,374 | 2459391 to 2460559 |
| Kepler | kplr007289317 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1243 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 18.1) | — | 0.01581 +0.00066 −0.00060 | 89.14 +0.51 −0.45 | 0.449 +0.162 −0.247 | 30.00 +2.89 −3.21 | 3.872 +0.138 −0.098 | 250 +21 −18 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455697.30790 ± 0.00341, P 16.8320445 ± 0.000136 d, 242 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1243 b folded, Kepler](figures/Kepler-1243_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1243 b subtracted; 74,125 points over 1168.55 d, white noise 24180 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.545509 d | 5029 | 0.456 | 5.908 | 67 | candidate |
| 8.516268 d | 4140 | 3.3 | 5.73 | 13 | candidate |
| 4.031969 d | 5121 | 1.05 | 5.566 | 25 | candidate |
| 0.5274589 d | 2170 | 0.72 | 5.492 | 197 | candidate |
| 1.216551 d | 2802 | 1.01 | 5.463 | 84 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1243 b subtracted; 64,576 points over 1459.41 d, white noise 296.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.193221 d | 109.9 | 2.63 | 10.11 | 180 | threshold |
| 60.65692 d | 494.2 | 0.769 | 8.498 | 0 | residue (0 transits with data) |
| 95.6959 d | 469.1 | 1.28 | 8.204 | 9 | residue (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 8, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.0σ (183 and 882 ppm): an eclipsing binary at 191.3918 d?) |
| 90.98395 d | 371.6 | 1.79 | 8.115 | 15 | residue (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 8, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (179 and 597 ppm): an eclipsing binary at 181.9679 d?) |
| 84.70086 d | 356.2 | 1.78 | 7.685 | 15 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 9, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (594 and 204 ppm): an eclipsing binary at 169.4017 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

