# Kepler-1475

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271970692 | 2 | 2 min | 35,323 | 2460507 to 2460559 |
| Kepler | kplr008636333 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1475 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.67) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 12.3) | — | 0.01823 +0.00084 −0.00080 | 89.70 +0.18 −0.15 | 0.367 +0.154 −0.209 | 70.94 +4.10 −4.93 | 8.351 +0.326 −0.360 | 332 +31 −28 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455687.60744 ± 0.00704, P 82.1735270 ± 0.00137 d, 314 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1475 b folded, Kepler](figures/Kepler-1475_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1475 b subtracted; 35,149 points over 52.654 d, white noise 31040 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.09844 d | 12980 | 2.72 | 5.657 | 3 | candidate |
| 14.00196 d | 12340 | 2.69 | 5.267 | 3 | candidate |
| 4.509135 d | 14810 | 0.499 | 5.26 | 11 | candidate |
| 1.266471 d | 7223 | 0.6 | 5.168 | 38 | candidate |
| 21.92388 d | 15030 | 1.67 | 5.135 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1475 b subtracted; 64,570 points over 1459.45 d, white noise 379.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.51298 d | 208.8 | 4.63 | 5.857 | 15 | alias (one transit deviates (epoch 9, 4.7σ; another planet's transit or a gap's edge?)) |
| 8.783087 d | 199.1 | 0.465 | 5.601 | 0 |  (0 transits with data) |
| 2.958362 d | 113.8 | 0.471 | 5.508 | 0 |  (0 transits with data) |
| 19.10359 d | 118.6 | 2.71 | 5.493 | 71 | candidate |
| 24.2909 d | 171.4 | 1.59 | 5.437 | 55 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

