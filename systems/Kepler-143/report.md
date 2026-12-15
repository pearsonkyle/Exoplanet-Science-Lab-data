# Kepler-143

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28364164 | 10 | 30 min, 10 min, 3 min, 2 min | 91,736 | 2458683 to 2460584 |
| Kepler | kplr011521793 | 17 | 29 min, 59 s | 91,078 | 2454965 to 2456424 |

## Kepler-143 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 15) | — | 0.02520 +0.01495 −0.01510 | 85.42 +1.55 −1.76 | 1.599 +0.651 −0.513 | 20.19 +0.95 −0.73 | 0.000 +0.000 −0.000 | 635 +977 −533 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455695.97265 ± 0.000911, P 16.0075128 ± 0.0000346 d, 240 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-143 b folded, Kepler](figures/Kepler-143_b_kepler_fold.svg)

## Kepler-143 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 37) | — | 0.02073 +0.00045 −0.00040 | 88.42 +0.11 −0.11 | 0.786 +0.026 −0.028 | 28.50 +1.27 −1.02 | 4.713 +0.166 −0.162 | 430 +19 −17 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 52 transits folded at one period: T0 2455701.86740 ± 0.00383, P 27.0824540 ± 0.000246 d, 366 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-143 c folded, Kepler](figures/Kepler-143_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-143 b, Kepler-143 c subtracted; 91,282 points over 1900.97 d, white noise 8576 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.9932 d | 9380 | 4.98 | 7.041 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 59.52166 d | 9380 | 4.98 | 7.041 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 95.96295 d | 11730 | 3.86 | 6.937 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 66.52107 d | 8992 | 3.28 | 6.883 | 3 | candidate (single event: one transit carries 56% of the SNR²; odd/even depths differ by 3.1σ (7206 and 17578 ppm): an eclipsing binary at 133.0421 d?) |
| 97.57568 d | 12740 | 3.86 | 6.569 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-143 b, Kepler-143 c subtracted; 90,768 points over 1459.45 d, white noise 186.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.72001 d | 153.4 | 2.62 | 5.909 | 12 | candidate |
| 5.542611 d | 63.68 | 0.77 | 5.765 | 4 | alias (odd/even transits offset by -18.1 min (3.5σ): an eccentric eclipsing binary at 11.0852 d?) |
| 2.42672 d | 37.37 | 0.836 | 5.352 | 8 | alias |
| 4.931671 d | 36.63 | 1.77 | 5.284 | 249 | candidate |
| 1.381004 d | 29.72 | 0.698 | 5.139 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

