# Kepler-1179

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164658882 | 5 | 2 min | 80,418 | 2460313 to 2460559 |
| Kepler | kplr010583761 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1179 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 494 | folded (SNR 28) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 537 transits folded at one period: T0 2455693.25402 ± 0.000844, P 2.6850587 ± 0.00000538 d, 221 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1179 b subtracted; 79,955 points over 246.343 d, white noise 8918 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.19276 d | 7804 | 3.66 | 10.79 | 2 | untested (single event: one transit carries 53% of the SNR²) |
| 18.57414 d | 2689 | 4.13 | 7.248 | 6 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 9, 4.2σ; another planet's transit or a gap's edge?)) |
| 14.41462 d | 2283 | 3.19 | 6.853 | 10 | alias (one transit deviates (epoch 12, 3.8σ; another planet's transit or a gap's edge?)) |
| 35.54946 d | 3597 | 4.41 | 6.83 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 22.49723 d | 2981 | 3.47 | 6.536 | 5 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (1188 and 4588 ppm): an eclipsing binary at 44.9945 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1179 b subtracted; 64,556 points over 1459.45 d, white noise 198 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.21818 d | 102.6 | 2.81 | 6.256 | 36 | candidate |
| 10.65776 d | 56.3 | 2.48 | 5.921 | 127 | candidate |
| 1.781528 d | 40.35 | 0.631 | 5.107 | 0 |  (0 transits with data) |
| 0.5534258 d | 30.79 | 0.324 | 4.982 | 0 |  (0 transits with data) |
| 2.463825 d | 19.51 | 3.06 | 4.812 | 539 | candidate (one transit deviates (epoch 570, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

