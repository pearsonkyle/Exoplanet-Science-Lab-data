# Kepler-1583

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158270841 | 12 | 30 min, 2 min | 155,299 | 2458683 to 2460559 |
| Kepler | kplr010063208 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1583 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 150 | folded (SNR 10.6) | — | 0.00581 +0.00027 −0.00029 | 89.26 +0.48 −0.62 | 0.225 +0.180 −0.147 | 17.41 +0.57 −0.66 | 3.975 +0.160 −0.198 | 34 +3 −3 | ok, 147 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 156 transits folded at one period: T0 2455693.45831 ± 0.00378, P 9.3282210 ± 0.0000837 d, 34.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1583 b folded, Kepler](figures/Kepler-1583_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1583 b subtracted; 154,655 points over 1875.84 d, white noise 5182 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.36. Listed: 94.3609 d (11330 ppm, SNR 20.69, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.3609 d | 11330 | 3.08 | 20.69 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (13604 and 5766 ppm): an eclipsing binary at 188.7218 d?) |
| 92.85376 d | 9986 | 3.07 | 18.76 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 9.2σ (13629 and 3112 ppm): an eclipsing binary at 185.7075 d?) |
| 88.87552 d | 6857 | 3.1 | 16.2 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 20, 10.3σ; another planet's transit or a gap's edge?)) |
| 86.1245 d | 7109 | 2.79 | 14.92 | 3 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 107.3; odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (2781 and 9338 ppm): an eclipsing binary at 172.2490 d?) |
| 33.18254 d | 2114 | 2.71 | 9.39 | 11 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 54, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.5σ (251 and 3268 ppm): an eclipsing binary at 66.3651 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1583 b subtracted; 64,568 points over 1459.45 d, white noise 97.98 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.031796 d | 30.81 | 0.375 | 6.304 | 0 |  (0 transits with data) |
| 7.440967 d | 33.88 | 0.974 | 5.901 | 0 |  (0 transits with data) |
| 4.208394 d | 35.68 | 0.519 | 5.895 | 0 |  (0 transits with data) |
| 1.704247 d | 27.04 | 0.331 | 5.679 | 0 |  (0 transits with data) |
| 62.81306 d | 60.47 | 2.33 | 5.663 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
