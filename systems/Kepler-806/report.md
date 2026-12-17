# Kepler-806

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272172942 | 9 | 30 min, 2 min | 131,306 | 2458683 to 2460559 |
| Kepler | kplr008700771 | 18 | 29 min, 59 s | 140,200 | 2454954 to 2456424 |

## Kepler-806 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | part by part | — | 0.01937 +0.00088 −0.00100 | 87.71 +0.77 −0.56 | 0.433 +0.083 −0.140 | 10.77 +0.46 −0.42 | 5.350 +0.194 −0.118 | 375 +35 −38 | ok, not converged, 28 windows |
| Kepler | 153 | folded (SNR 27.4) | — | 0.00726 +0.00016 −0.00015 | 87.62 +0.58 −0.45 | 0.444 +0.067 −0.095 | 10.68 +0.45 −0.40 | 5.238 +0.085 −0.069 | 53 +2 −2 | ok, 150 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458724.73071 ± null, P 8.1812079 ± 0.00387 d, 107 ppm in the fold.

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455691.25396 ± 0.00485, P 8.0922126 ± 0.0000925 d, 48.9 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-806 b folded, TESS](figures/Kepler-806_b_tess_fold.svg)

![Kepler-806 b folded, Kepler](figures/Kepler-806_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-806 b subtracted; 127,697 points over 1869.06 d, white noise 1930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.75898 d | 1577 | 1.6 | 7.089 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 90.96869 d | 1482 | 1.73 | 6.937 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 82.69881 d | 1482 | 1.73 | 6.937 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 60.6458 d | 1482 | 1.73 | 6.937 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 79.10321 d | 1167 | 1.73 | 6.629 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-806 b subtracted; 139,658 points over 1470.43 d, white noise 63.75 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 87.4833 d (169.2 ppm, SNR 10.54, 2 transits); 51.0309 d (103.6 ppm, SNR 9.41, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.8873 d | 218.3 | 0.895 | 11.36 | 1 | threshold (1 transit with data) |
| 72.47278 d | 145.7 | 0.917 | 10.69 | 1 |  (1 transit with data) |
| 73.96386 d | 174.7 | 0.773 | 10.68 | 1 |  (1 transit with data) |
| 87.4833 d | 169.2 | 0.817 | 10.54 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 20.8σ; another planet's transit or a gap's edge?)) |
| 51.0309 d | 103.6 | 0.96 | 9.41 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 28, 17.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

