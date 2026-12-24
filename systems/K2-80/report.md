# K2-80

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 242961495 | 7 | 2 min | 110,222 | 2458438 to 2460259 |
| K2 | ktwo210403955 | 1 | 29 min | 2,971 | 2457062 to 2457133 |

## K2-80 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 14.5 | 0.02573 +0.00168 −0.00139 | 89.34 +0.45 −0.43 | 0.387 +0.211 −0.259 | 33.25 +3.09 −2.82 | 4.079 +0.318 −0.312 | 662 +89 −70 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-80 b folded, K2](figures/K2-80_b_k2_fold.svg)

## K2-80 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 4.57) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.57; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-80 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 6.51) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 24.6 | 0.02710 +0.00141 −0.00126 | 89.35 +0.36 −0.30 | 0.521 +0.144 −0.260 | 45.66 +5.43 −5.51 | 4.272 +0.175 −0.157 | 734 +79 −67 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.51; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-80 d folded, K2](figures/K2-80_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-80 b, K2-80 c, K2-80 d subtracted; 109,855 points over 1821.25 d, white noise 2752 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.46787 d | 4567 | 0.981 | 11.02 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 99.61418 d | 2602 | 2.28 | 9.864 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 77.95892 d | 2602 | 2.28 | 9.864 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 68.96325 d | 1972 | 2.48 | 9.486 | 3 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (1031 and 2432 ppm): an eclipsing binary at 137.9265 d?) |
| 79.34546 d | 2820 | 1.77 | 9.433 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-80 b, K2-80 c, K2-80 d subtracted; 2,856 points over 70.3057 d, white noise 135.3 ppm; periods 0.5 to 35.153 d; the periodogram's noise floor is SNR 15.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.32156 d | 11990 | 1.86 | 64.47 | 1 | alias (1 transit with data; odd/even depths differ by 37.5σ (1085 and 12365 ppm): an eclipsing binary at 68.6431 d?) |
| 25.26179 d | 11730 | 1.82 | 64.01 | 1 | threshold (1 transit with data) |
| 17.41155 d | 15050 | 0.641 | 63.02 | 0 | unstable (0 transits with data) |
| 20.35747 d | 14830 | 0.658 | 63.02 | 0 | unstable (0 transits with data) |
| 18.39013 d | 15940 | 0.592 | 63.02 | 0 | unstable (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
