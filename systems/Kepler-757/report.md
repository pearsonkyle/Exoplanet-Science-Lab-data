# Kepler-757

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360022783 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006060203 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Kepler-757 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 1239 | folded (SNR 19) | — | 0.01033 +0.00103 −0.00114 | 77.33 +1.97 −1.61 | 0.780 +0.056 −0.095 | 3.54 +0.20 −0.19 | 1.465 +0.181 −0.148 | 107 +22 −22 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1331 transits folded at one period: T0 2455694.60102 ± 0.00119, P 1.0226776 ± 0.00000289 d, 106 ppm in the fold.

Kepler fit: 137 of 273 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-757 b folded, Kepler](figures/Kepler-757_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-757 b subtracted; 36,400 points over 52.6539 d, white noise 21310 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5071729 d | 3476 | 0.41 | 5.161 | 103 | alias |
| 0.5213619 d | 3105 | 0.508 | 4.993 | 98 | candidate |
| 2.551389 d | 4708 | 1.08 | 4.851 | 19 | candidate |
| 0.7968177 d | 2513 | 1.11 | 4.829 | 64 | candidate |
| 19.95705 d | 5160 | 5.43 | 4.805 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-757 b subtracted; 455,813 points over 1459.45 d, white noise 302.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.51063 d | 463.1 | 1.46 | 8.424 | 12 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.5σ (232 and 845 ppm): an eclipsing binary at 185.0213 d?) |
| 55.36738 d | 347.8 | 1.23 | 8.143 | 15 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 17, 12.4σ; another planet's transit or a gap's edge?); odd/even transits offset by -22.8 min (3.3σ): an eccentric eclipsing binary at 110.7348 d?) |
| 75.31612 d | 280.6 | 1.95 | 7.227 | 18 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (158 and 400 ppm): an eclipsing binary at 150.6322 d?) |
| 88.5809 d | 283.1 | 2.2 | 6.955 | 14 | alias (inconsistent depths: χ²/dof 6.7) |
| 85.21575 d | 245.9 | 2.6 | 6.904 | 16 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 15.2; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (380 and 141 ppm): an eclipsing binary at 170.4315 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

