# K2-201

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 125060509 | 1 | 2 min | 15,448 | 2460803 to 2460828 |
| K2 | ktwo216008129 | 1 | 29 min | 3,219 | 2457302 to 2457383 |

## K2-201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| K2 | 65 | folded (SNR 8.77) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 77 transits folded at one period: T0 2457342.25505 ± 0.00174, P 1.0597466 ± 0.0000785 d, 255 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-201 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.33) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 14.3 | 0.03126 +0.00141 −0.00139 | 89.55 +0.30 −0.28 | 0.299 +0.180 −0.196 | 38.00 +1.11 −1.09 | 4.493 +0.194 −0.290 | 977 +90 −85 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.33; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457342.537854 ± 0.005630, P 22.80646772 ± 6.5e-3 d; χ²ᵣ 0.8444, scatter 7.851 min (median error 14.3 min). No flag.

![O − C of K2-201 c](figures/K2-201_c_oc.svg)

![K2-201 c folded, K2](figures/K2-201_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-201 b, K2-201 c subtracted; 15,376 points over 24.9589 d, white noise 2358 ppm; periods 0.5 to 12.479 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.321761 d | 1855 | 0.77 | 4.803 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 6.082359 d | 1982 | 0.628 | 4.636 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 10.45056 d | 1138 | 3.02 | 4.359 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 3.344413 d | 1212 | 0.714 | 4.292 | 6 | candidate (single event: one transit carries 60% of the SNR²) |
| 1.125175 d | 931.1 | 0.359 | 4.158 | 19 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-201 b, K2-201 c subtracted; 3,040 points over 81.2368 d, white noise 130.4 ppm; periods 0.5 to 40.618 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.56721 d | 6654 | 3.43 | 28.51 | 1 | threshold (1 transit with data) |
| 25.6587 d | 8586 | 2.6 | 27.06 | 1 | threshold (1 transit with data; odd/even depths differ by 20.9σ (-6 and 8574 ppm): an eclipsing binary at 51.3174 d?) |
| 22.32696 d | 6013 | 1.74 | 25.61 | 1 | residue (1 transit with data) |
| 20.83756 d | 6335 | 1.21 | 25.38 | 1 | unstable (1 transit with data) |
| 16.17172 d | 7070 | 0.655 | 23.71 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

