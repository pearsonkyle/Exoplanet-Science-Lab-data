# Kepler-1428

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28234022 | 11 | 30 min, 10 min, 3 min, 2 min | 110,077 | 2458683 to 2460584 |
| Kepler | kplr011572193 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1428 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 12.1) | — | 0.01230 +0.00064 −0.00068 | 84.03 +0.33 −0.35 | 0.888 +0.012 −0.015 | 8.53 +0.39 −0.37 | 4.668 +0.168 −0.143 | 151 +16 −16 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455699.56682 ± 0.00395, P 10.6761417 ± 0.0001 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1428 b folded, Kepler](figures/Kepler-1428_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1428 b subtracted; 109,506 points over 1900.97 d, white noise 8492 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.76752 d | 9837 | 3.28 | 6.944 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 96.05604 d | 9006 | 3.56 | 6.914 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 88.77559 d | 7224 | 6.38 | 6.801 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 77.13568 d | 10540 | 3.86 | 6.34 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 17.08542 d | 3152 | 1.59 | 5.083 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1428 b subtracted; 64,556 points over 1459.45 d, white noise 169 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.08293 d | 93.49 | 16.4 | 6.204 | 15 | alias (inconsistent depths: χ²/dof 3.9; odd/even depths differ by 4.7σ; odd/even depths differ by 4.5σ (167 and 33 ppm): an eclipsing binary at 192.1659 d?) |
| 4.184123 d | 59.89 | 0.916 | 5.947 | 0 |  (0 transits with data) |
| 5.450869 d | 24.25 | 10.3 | 5.244 | 249 | candidate |
| 2.12424 d | 37.83 | 0.864 | 5.128 | 0 |  (0 transits with data) |
| 3.996695 d | 49.97 | 0.902 | 4.999 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

