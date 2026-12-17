# Kepler-972

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271967039 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007765528 | 25 | 29 min, 59 s | 577,866 | 2454965 to 2456424 |

## Kepler-972 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 179 | folded (SNR 22.2) | — | 0.02636 +0.00109 −0.00113 | 87.20 +0.45 −0.44 | 0.696 +0.057 −0.073 | 14.28 +1.06 −0.96 | 2.834 +0.128 −0.109 | 695 +59 −58 | ok, not converged, 179 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455691.90725 ± 0.00164, P 7.0393276 ± 0.0000274 d, 717 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-972 b folded, Kepler](figures/Kepler-972_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-972 b subtracted; 36,403 points over 52.654 d, white noise 26690 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.514491 d | 8083 | 0.15 | 5.527 | 99 | candidate |
| 4.065754 d | 10940 | 0.642 | 5.407 | 12 | candidate |
| 4.914357 d | 12170 | 0.542 | 5.262 | 11 | candidate |
| 0.8420987 d | 5141 | 0.505 | 5.033 | 60 | alias |
| 2.627317 d | 7008 | 0.862 | 4.97 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-972 b subtracted; 576,291 points over 1459.46 d, white noise 350.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.577645 d | 176.6 | 26.1 | 13.26 | 233 | threshold (inconsistent depths: χ²/dof 2.5) |
| 2.784827 d | 109.9 | 22.6 | 10.89 | 472 | alias (inconsistent depths: χ²/dof 2.2; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (59 and 164 ppm): an eclipsing binary at 5.5697 d?) |
| 5.515863 d | 140.2 | 22.6 | 9.846 | 237 | threshold (inconsistent depths: χ²/dof 2.0) |
| 56.30579 d | 436.9 | 22.3 | 9.444 | 24 | residue (inconsistent depths: χ²/dof 9.9) |
| 11.1574 d | 196.3 | 19.7 | 9.007 | 114 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.503, 99% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

