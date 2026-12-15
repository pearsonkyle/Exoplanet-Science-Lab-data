# Kepler-1811

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122294261 | 2 | 2 min | 35,077 | 2460480 to 2460559 |
| Kepler | kplr005005121 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1811 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.64) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 16.8) | — | 0.02129 +0.00080 −0.00088 | 89.32 +0.09 −0.07 | 0.715 +0.042 −0.061 | 60.39 +3.41 −2.93 | 7.037 +0.343 −0.268 | 453 +35 −37 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455685.27770 ± 0.00588, P 76.4214744 ± 0.00107 d, 403 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1811 b folded, Kepler](figures/Kepler-1811_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1811 b subtracted; 34,881 points over 79.3179 d, white noise 53120 ppm; periods 0.5 to 32.713 d; the periodogram's noise floor is SNR 3.08. Listed: 16.81606 d (98350 ppm, SNR 8.336, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.81606 d | 98350 | 1.1 | 8.336 | 2 | candidate (single event: one transit carries 94% of the SNR²) |
| 22.01521 d | 96470 | 1.17 | 8.007 | 1 |  (1 transit with data) |
| 14.54191 d | 54300 | 1.05 | 7.606 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 4, 3.7σ; another planet's transit or a gap's edge?)) |
| 11.23153 d | 47720 | 0.968 | 7.562 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 5, 4.5σ; another planet's transit or a gap's edge?)) |
| 22.63771 d | 62840 | 1.22 | 7.427 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1811 b subtracted; 64,567 points over 1459.45 d, white noise 344.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.088237 d | 61.66 | 0.531 | 5.744 | 0 |  (0 transits with data) |
| 15.79968 d | 127.4 | 1.77 | 5.732 | 85 | candidate |
| 21.09957 d | 122.3 | 2.2 | 5.359 | 65 | candidate |
| 6.264141 d | 79.97 | 1.59 | 5.325 | 202 | candidate |
| 7.032445 d | 83.62 | 1.53 | 5.221 | 187 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

