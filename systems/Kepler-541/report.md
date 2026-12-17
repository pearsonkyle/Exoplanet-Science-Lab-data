# Kepler-541

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138569175 | 8 | 10 min, 2 min | 88,223 | 2459391 to 2460559 |
| Kepler | kplr003353050 | 19 | 29 min, 59 s | 266,385 | 2454954 to 2456424 |

## Kepler-541 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 46) | — | 0.01385 +0.00029 −0.00031 | 85.36 +0.97 −0.96 | 0.524 +0.076 −0.088 | 6.48 +0.32 −0.37 | 5.232 +0.074 −0.065 | 192 +8 −8 | ok, not converged, 210 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455688.15515 ± 0.00456, P 5.0800552 ± 0.0000546 d, 186 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-541 b folded, Kepler](figures/Kepler-541_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-541 b subtracted; 87,815 points over 1168.56 d, white noise 6035 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.22388 d | 69030 | 0.618 | 21.11 | 1 | threshold (1 transit with data) |
| 67.83243 d | 55310 | 0.509 | 19.62 | 1 | alias (1 transit with data) |
| 85.78366 d | 23720 | 0.509 | 12.81 | 1 |  (1 transit with data) |
| 89.47567 d | 22150 | 0.509 | 12.44 | 1 |  (1 transit with data) |
| 84.27139 d | 14800 | 1.05 | 11.4 | 2 | alias (one transit deviates (epoch 0, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 5.9σ (11959 and 35064 ppm): an eclipsing binary at 168.5428 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-541 b subtracted; 265,661 points over 1470.42 d, white noise 151.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.68936 d | 50.48 | 7.18 | 6.28 | 33 | alias |
| 1.080887 d | 26.67 | 0.755 | 5.869 | 140 | candidate |
| 6.766545 d | 17.02 | 10.5 | 5.642 | 162 | alias |
| 4.301744 d | 20.36 | 4.29 | 5.314 | 256 | alias |
| 2.387866 d | 19.43 | 2.67 | 5.297 | 450 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

