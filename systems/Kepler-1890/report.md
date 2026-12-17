# Kepler-1890

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137754713 | 9 | 30 min, 10 min, 2 min | 89,445 | 2458683 to 2460559 |
| Kepler | kplr005450893 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1890 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | part by part | — | 0.01749 +0.00016 −0.00035 | 89.18 +0.59 −0.86 | 0.148 +0.156 −0.104 | 10.42 +0.45 −0.46 | 3.499 +0.191 −0.154 | 306 +6 −12 | ok, 50 windows |
| Kepler | 284 | folded (SNR 13.3) | — | 0.00571 +0.00025 −0.00022 | 88.82 +0.82 −0.91 | 0.216 +0.159 −0.150 | 10.45 +0.42 −0.40 | 3.434 +0.143 −0.166 | 33 +3 −2 | ok, 283 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458697.75919 ± null, P 4.7966801 ± 0.000435 d, 306 ppm in the fold.

Kepler: too shallow to time transit by transit; all 302 transits folded at one period: T0 2455687.04403 ± 0.00294, P 4.8205145 ± 0.0000333 d, 33.8 ppm in the fold.

TESS fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1890 b folded, TESS](figures/Kepler-1890_b_tess_fold.svg)

![Kepler-1890 b folded, Kepler](figures/Kepler-1890_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1890 b subtracted; 88,764 points over 1874.01 d, white noise 3186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.72835 d | 105700 | 0.383 | 67.43 | 1 | residue (1 transit with data) |
| 53.30384 d | 101100 | 0.383 | 64.61 | 1 | residue (1 transit with data; odd/even depths differ by 53.3σ (3966 and 175669 ppm): an eclipsing binary at 106.6077 d?) |
| 62.18781 d | 100500 | 0.383 | 64.42 | 1 | residue (1 transit with data) |
| 93.53693 d | 100100 | 0.383 | 64.11 | 1 | residue (1 transit with data) |
| 66.57613 d | 99370 | 0.383 | 63.84 | 1 | residue (1 transit with data; odd/even depths differ by 68.4σ (175764 and 3693 ppm): an eclipsing binary at 133.1523 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1890 b subtracted; 65,057 points over 1470.42 d, white noise 93.84 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.95543 d | 45.12 | 5.5 | 6.221 | 21 | candidate |
| 2.554803 d | 23.97 | 0.689 | 5.905 | 0 |  (0 transits with data) |
| 1.979966 d | 18.35 | 0.782 | 5.483 | 0 |  (0 transits with data) |
| 3.093727 d | 27.2 | 0.545 | 5.423 | 0 |  (0 transits with data) |
| 0.5337318 d | 10.83 | 0.581 | 5.36 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

