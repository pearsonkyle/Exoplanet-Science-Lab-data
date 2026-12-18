# Kepler-1343

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27081773 | 4 | 2 min | 64,368 | 2460368 to 2460584 |
| Kepler | kplr012164564 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1343 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 393 | folded (SNR 18) | — | 0.01991 +0.00076 −0.00071 | 82.70 +0.65 −0.62 | 0.862 +0.022 −0.026 | 6.79 +0.46 −0.41 | 2.077 +0.087 −0.087 | 396 +31 −28 | ok, 389 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 419 transits folded at one period: T0 2455712.10672 ± 0.0016, P 3.3518375 ± 0.0000131 d, 301 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1343 b folded, Kepler](figures/Kepler-1343_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1343 b subtracted; 64,014 points over 216.64 d, white noise 49630 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.28944 d | 15700 | 0.282 | 5.419 | 40 | candidate |
| 2.181683 d | 10160 | 0.657 | 5.368 | 41 | candidate |
| 0.501566 d | 3750 | 1.01 | 5.138 | 176 | candidate |
| 6.022581 d | 19600 | 0.422 | 5.045 | 15 | candidate |
| 0.6014663 d | 5766 | 0.489 | 5.04 | 146 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1343 b subtracted; 62,943 points over 1421.2 d, white noise 559.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.77979 d | 377.5 | 5.17 | 7.24 | 14 | threshold (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 8, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (136 and 627 ppm): an eclipsing binary at 183.5596 d?) |
| 62.95006 d | 476.4 | 2 | 7.096 | 22 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.5) |
| 42.97307 d | 460.7 | 1.39 | 6.825 | 28 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 18, 8.1σ; another planet's transit or a gap's edge?)) |
| 60.8062 d | 493.9 | 1.6 | 6.656 | 22 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 13, 8.2σ; another planet's transit or a gap's edge?)) |
| 57.29778 d | 439.9 | 1.95 | 6.536 | 22 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 13, 8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

