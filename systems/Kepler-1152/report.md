# Kepler-1152

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159382189 | 7 | 2 min | 125,899 | 2459391 to 2460559 |
| Kepler | kplr008229458 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 806 | folded (SNR 24.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 872 transits folded at one period: T0 2455694.59466 ± 0.00106, P 1.6468010 ± 0.00000415 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1152 b subtracted; 125,356 points over 1168.55 d, white noise 11000 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.73045 d | 11750 | 1.05 | 7.537 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 68.84846 d | 11780 | 1.05 | 7.498 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 96.38785 d | 8404 | 1.05 | 6.658 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 64.25857 d | 8404 | 1.05 | 6.658 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 52.77997 d | 3683 | 4.04 | 6.061 | 4 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1152 b subtracted; 64,567 points over 1459.45 d, white noise 287.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.82017 d | 95.15 | 5.22 | 7.536 | 91 | threshold (inconsistent depths: χ²/dof 2.0) |
| 92.37468 d | 224 | 6.02 | 7.41 | 14 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 12, 10.7σ; another planet's transit or a gap's edge?)) |
| 44.44654 d | 111.1 | 7.53 | 7.21 | 32 | threshold (one transit deviates (epoch 28, 3.9σ; another planet's transit or a gap's edge?)) |
| 46.12085 d | 171.7 | 4.53 | 6.302 | 25 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 25, 7.9σ; another planet's transit or a gap's edge?)) |
| 29.63992 d | 113.6 | 5.03 | 6.15 | 45 | alias (one transit deviates (epoch 11, -3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

