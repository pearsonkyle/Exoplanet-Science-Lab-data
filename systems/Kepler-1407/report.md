# Kepler-1407

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120042828 | 3 | 2 min | 50,144 | 2460313 to 2460533 |
| Kepler | kplr006103377 | 5 | 29 min | 15,922 | 2454965 to 2456391 |

## Kepler-1407 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | folded (SNR 7.9) | — | 0.01596 +0.00101 −0.00098 | 89.57 +0.28 −0.36 | 0.196 +0.151 −0.128 | 25.72 +1.17 −1.19 | 5.890 +0.268 −0.297 | 255 +33 −30 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455672.42382 ± 0.00809, P 20.0711589 ± 0.000394 d, 239 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1407 b folded, Kepler](figures/Kepler-1407_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1407 b subtracted; 49,824 points over 220.278 d, white noise 22670 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.74668 d | 11420 | 3.34 | 6.866 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 14.65504 d | 13100 | 1.96 | 6.235 | 3 | candidate (single event: one transit carries 73% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (23795 and 8918 ppm): an eclipsing binary at 29.3101 d?) |
| 14.46047 d | 11310 | 1.62 | 6.182 | 5 | candidate (single event: one transit carries 62% of the SNR²) |
| 25.7979 d | 16120 | 1.38 | 5.869 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 4.794449 d | 4087 | 3.41 | 5.619 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1407 b subtracted; 15,863 points over 1426.41 d, white noise 395.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Listed: 7.039575 d (238.8 ppm, SNR 8.957, 48 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.039575 d | 238.8 | 2.81 | 8.957 | 48 | candidate |
| 21.11904 d | 305.2 | 3.04 | 7.037 | 17 | alias |
| 3.519824 d | 135.9 | 2.65 | 6.84 | 92 | alias (one transit deviates (epoch 288, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 4.8σ (243 and 51 ppm): an eclipsing binary at 7.0396 d?) |
| 83.50959 d | 738.6 | 3.23 | 6.176 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 51.18564 d | 567 | 2.3 | 6.015 | 5 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

