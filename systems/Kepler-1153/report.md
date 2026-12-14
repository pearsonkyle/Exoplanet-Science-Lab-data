# Kepler-1153

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158987296 | 2 | 2 min | 30,520 | 2460480 to 2460559 |
| Kepler | kplr009336200 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1153 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 765 | folded (SNR 23.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 817 transits folded at one period: T0 2455694.83129 ± 0.00161, P 1.7558467 ± 0.00000673 d, 283 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1153 b subtracted; 30,331 points over 79.318 d, white noise 51720 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.42205 d | 33130 | 0.916 | 6.094 | 4 | candidate |
| 2.285898 d | 25960 | 0.351 | 6.011 | 16 | candidate |
| 13.04187 d | 52730 | 2 | 5.958 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 8.086889 d | 20670 | 1.95 | 5.933 | 5 | candidate |
| 4.31673 d | 26010 | 0.673 | 5.739 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1153 b subtracted; 64,571 points over 1459.45 d, white noise 586.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.79965 d | 165.5 | 6.36 | 8.095 | 85 | threshold (one transit deviates (epoch 36, 6.9σ; another planet's transit or a gap's edge?)) |
| 1.664177 d | 57.03 | 4.21 | 6.659 | 811 | unstable (inconsistent depths: χ²/dof 1.4) |
| 0.9292489 d | 37.91 | 4.88 | 6.499 | 1447 | alias (inconsistent depths: χ²/dof 1.5) |
| 0.83201 d | 41.18 | 3.65 | 6.292 | 1611 | alias (inconsistent depths: χ²/dof 1.2) |
| 1.585586 d | 57.45 | 3.49 | 6.232 | 844 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

