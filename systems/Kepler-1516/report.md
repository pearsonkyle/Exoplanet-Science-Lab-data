# Kepler-1516

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159763612 | 4 | 2 min | 71,934 | 2460313 to 2460559 |
| Kepler | kplr008494410 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1516 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 28.1) | — | 0.01321 +0.00027 −0.00028 | 88.88 +0.75 −0.99 | 0.176 +0.145 −0.119 | 9.04 +0.17 −0.30 | 6.126 +0.078 −0.100 | 175 +7 −7 | ok, 181 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 201 transits folded at one period: T0 2455697.90104 ± 0.00524, P 7.2593448 ± 0.0000903 d, 168 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1516 b folded, Kepler](figures/Kepler-1516_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1516 b subtracted; 71,585 points over 246.347 d, white noise 14840 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.87. Listed: 52.21459 d (20010 ppm, SNR 16.22, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.21459 d | 20010 | 3.07 | 16.22 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 41.77167 d | 19990 | 3.07 | 16.21 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 55.49109 d | 16790 | 2.61 | 12.6 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?)) |
| 65.44389 d | 14380 | 3.34 | 12.2 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (21605 and 5711 ppm): an eclipsing binary at 130.8878 d?) |
| 26.7801 d | 10380 | 1.92 | 9.59 | 4 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 8, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (4868 and 16229 ppm): an eclipsing binary at 53.5602 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1516 b subtracted; 64,509 points over 1459.45 d, white noise 243.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31443 d | 131.7 | 1.57 | 6.026 | 49 | candidate |
| 41.22196 d | 161 | 1.66 | 5.817 | 30 | candidate |
| 0.8528836 d | 50.21 | 0.296 | 5.489 | 0 |  (0 transits with data) |
| 2.698301 d | 47.42 | 0.89 | 5.084 | 0 |  (0 transits with data) |
| 0.9487745 d | 44.64 | 0.332 | 4.944 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
