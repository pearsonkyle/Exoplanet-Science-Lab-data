# Kepler-1209

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399953998 | 12 | 30 min, 2 min | 156,432 | 2458683 to 2460559 |
| Kepler | kplr011342416 | 15 | 29 min | 51,970 | 2454954 to 2456424 |

## Kepler-1209 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 19.2) | — | 0.01013 +0.00040 −0.00043 | 88.64 +0.61 −0.42 | 0.714 +0.087 −0.224 | 30.05 +7.03 −4.30 | 4.608 +0.110 −0.079 | 103 +8 −9 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455687.02332 ± 0.00412, P 25.3690320 ± 0.000246 d, 87.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1209 b folded, Kepler](figures/Kepler-1209_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1209 b subtracted; 155,644 points over 1875.82 d, white noise 3132 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.64381 d | 1697 | 5.01 | 10.25 | 4 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 4, -3.2σ; another planet's transit or a gap's edge?)) |
| 93.13374 d | 2249 | 7.06 | 10.01 | 2 | candidate (single event: one transit carries 92% of the SNR²) |
| 91.57937 d | 1818 | 7.06 | 9.151 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, -3.6σ; another planet's transit or a gap's edge?)) |
| 88.91838 d | 2268 | 3.58 | 8.897 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 18, 2.5σ; another planet's transit or a gap's edge?)) |
| 80.41559 d | 1394 | 5.95 | 8.778 | 4 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 22, 3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1209 b subtracted; 51,783 points over 1470.42 d, white noise 81.07 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.000009 d | 31.3 | 0.488 | 6.383 | 0 |  (0 transits with data) |
| 9.220333 d | 14.03 | 7.11 | 6.273 | 119 | candidate |
| 0.9885963 d | 19.82 | 0.35 | 5.997 | 0 |  (0 transits with data) |
| 16.90033 d | 27.21 | 3 | 5.684 | 65 | residue |
| 3.257023 d | 15.91 | 1.6 | 5.558 | 320 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

