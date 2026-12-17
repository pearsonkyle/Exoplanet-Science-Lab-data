# Kepler-777

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123497954 | 2 | 2 min | 32,271 | 2460313 to 2460533 |
| Kepler | kplr008346392 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-777 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 19.6) | — | 0.03252 +0.01603 −0.01372 | 87.42 +1.53 −2.98 | 0.810 +0.953 −0.479 | 18.04 +0.77 −0.71 | 1.564 +0.779 −1.564 | 1057 +1299 −704 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455695.65408 ± 0.00168, P 5.7281108 ± 0.0000228 d, 538 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-777 b folded, Kepler](figures/Kepler-777_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-777 b subtracted; 32,077 points over 220.277 d, white noise 32050 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.134006 d | 14480 | 1.14 | 5.947 | 8 | alias |
| 2.812421 d | 18810 | 0.301 | 5.745 | 17 | candidate |
| 8.586265 d | 10630 | 2.08 | 5.498 | 6 | residue |
| 8.887519 d | 15940 | 1.16 | 5.354 | 6 | candidate |
| 0.8553983 d | 9726 | 0.304 | 5.17 | 51 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-777 b subtracted; 64,586 points over 1459.45 d, white noise 709.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.44711 d | 741.1 | 1.96 | 7.459 | 17 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 11, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (1073 and 455 ppm): an eclipsing binary at 174.8942 d?) |
| 93.48072 d | 664.6 | 3.27 | 7.432 | 14 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 10, 9.3σ; another planet's transit or a gap's edge?)) |
| 80.93793 d | 603.2 | 2.86 | 7.146 | 16 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 9.2; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (985 and 278 ppm): an eclipsing binary at 161.8759 d?) |
| 2.101597 d | 176.1 | 0.611 | 6.011 | 0 |  (0 transits with data) |
| 5.173295 d | 280 | 0.572 | 5.816 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

