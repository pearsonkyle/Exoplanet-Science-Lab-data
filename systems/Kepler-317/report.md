# Kepler-317

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138890353 | 4 | 2 min | 73,161 | 2460313 to 2460559 |
| Kepler | kplr003967760 | 20 | 29 min, 59 s | 440,243 | 2454965 to 2456424 |

## Kepler-317 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 17.7) | — | 0.01974 +0.00066 −0.00064 | 88.92 +0.66 −0.60 | 0.291 +0.138 −0.176 | 15.21 +0.62 −0.69 | 2.687 +0.081 −0.052 | 390 +26 −25 | ok, 174 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455692.29149 ± 0.00238, P 5.5241686 ± 0.0000312 d, 375 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-317 b folded, Kepler](figures/Kepler-317_b_kepler_fold.svg)

## Kepler-317 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 10.9) | — | 0.01643 +0.00079 −0.00079 | 89.44 +0.39 −0.50 | 0.200 +0.166 −0.138 | 20.31 +0.83 −0.78 | 3.248 +0.125 −0.134 | 270 +26 −25 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455695.04255 ± 0.00301, P 8.7751411 ± 0.0000627 d, 269 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-317 c folded, Kepler](figures/Kepler-317_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-317 b, Kepler-317 c subtracted; 72,826 points over 246.345 d, white noise 54600 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6589638 d | 8290 | 0.43 | 6.266 | 154 | candidate |
| 5.323445 d | 13060 | 1.34 | 6.162 | 19 | residue |
| 2.465657 d | 7102 | 1.57 | 5.501 | 43 | candidate |
| 3.535854 d | 14470 | 0.535 | 5.243 | 29 | alias |
| 1.232271 d | 6108 | 1.05 | 5.193 | 82 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-317 b, Kepler-317 c subtracted; 439,136 points over 1459.46 d, white noise 617.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.62443 d | 278.4 | 7.3 | 7.002 | 18 | alias |
| 97.38234 d | 634.4 | 2.24 | 6.69 | 11 | candidate |
| 2.560693 d | 131 | 1.13 | 5.7 | 184 | alias (one transit deviates (epoch 429, 3.3σ; another planet's transit or a gap's edge?)) |
| 3.083811 d | 168.2 | 0.803 | 5.566 | 88 | alias (one transit deviates (epoch 446, -3.1σ; another planet's transit or a gap's edge?)) |
| 4.922645 d | 254.3 | 0.527 | 5.482 | 58 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

