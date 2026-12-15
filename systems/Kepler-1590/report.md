# Kepler-1590

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26416803 | 4 | 2 min | 67,420 | 2460313 to 2460559 |
| Kepler | kplr010730070 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1590 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 5.39) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 12) | — | 0.00844 +0.00035 −0.00036 | 89.33 +0.48 −0.50 | 0.189 +0.133 −0.135 | 16.11 +0.54 −0.65 | 3.543 +0.152 −0.096 | 71 +6 −6 | ok, 174 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455694.17319 ± 0.00316, P 7.6176199 ± 0.0000571 d, 71.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1590 b folded, Kepler](figures/Kepler-1590_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1590 b subtracted; 66,946 points over 246.342 d, white noise 33460 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.89836 d | 36680 | 3.87 | 8.558 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 26.6578 d | 47390 | 3.82 | 7.737 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 10.15082 d | 18030 | 3.08 | 7.12 | 10 | residue (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 3, 5.5σ; another planet's transit or a gap's edge?)) |
| 10.79403 d | 17810 | 4.11 | 6.903 | 8 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.0) |
| 17.15859 d | 31970 | 1.84 | 6.614 | 4 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1590 b subtracted; 64,602 points over 1459.45 d, white noise 187.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.36814 d | 65.25 | 0.745 | 5.842 | 0 |  (0 transits with data) |
| 8.564595 d | 49.63 | 1.78 | 5.526 | 154 | candidate |
| 1.077291 d | 29.32 | 0.632 | 5.499 | 0 |  (0 transits with data) |
| 2.93302 d | 33.48 | 1.25 | 5.32 | 241 | candidate |
| 3.717469 d | 45.03 | 0.858 | 5.314 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

