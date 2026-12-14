# Kepler-1149

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270857274 | 2 | 2 min | 35,645 | 2460507 to 2460559 |
| Kepler | kplr008892157 | 17 | 29 min, 59 s | 166,992 | 2454965 to 2456424 |

## Kepler-1149 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 294 | folded (SNR 18.9) | — | 0.01256 +0.00046 −0.00043 | 88.19 +1.16 −1.55 | 0.313 +0.211 −0.195 | 9.87 +0.49 −0.99 | 2.775 +0.063 −0.066 | 158 +12 −11 | ok, 301 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 335 transits folded at one period: T0 2455693.42166 ± 0.00238, P 3.7309189 ± 0.000021 d, 156 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1149 b folded, Kepler](figures/Kepler-1149_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1149 b subtracted; 35,483 points over 52.6539 d, white noise 22560 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7188036 d | 4577 | 6.37 | 9.742 | 71 | threshold |
| 1.436877 d | 5036 | 6.44 | 7.826 | 36 | alias |
| 2.156265 d | 4988 | 5.97 | 6.04 | 23 | alias |
| 2.874847 d | 5393 | 5.88 | 5.748 | 18 | alias |
| 4.312069 d | 6573 | 5.37 | 5.563 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1149 b subtracted; 166,399 points over 1459.45 d, white noise 304.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.03335 d | 317.8 | 2.43 | 6.557 | 10 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 11, 7.1σ; another planet's transit or a gap's edge?)) |
| 95.56318 d | 318.6 | 1.79 | 6.413 | 13 | alias |
| 28.75116 d | 182.6 | 1.58 | 6.129 | 39 | alias (one transit deviates (epoch 25, 5.5σ; another planet's transit or a gap's edge?)) |
| 17.76901 d | 113.1 | 2.38 | 5.729 | 62 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 58, 8.4σ; another planet's transit or a gap's edge?)) |
| 1.867516 d | 56.39 | 0.815 | 5.282 | 40 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

