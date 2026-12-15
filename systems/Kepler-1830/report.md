# Kepler-1830

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138968107 | 10 | 30 min, 10 min, 2 min | 90,071 | 2458683 to 2460559 |
| Kepler | kplr005716932 | 15 | 29 min | 52,283 | 2454954 to 2456424 |

## Kepler-1830 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | 18 | 16.3 | 0.01928 +0.00040 −0.00044 | 89.28 +0.14 −0.14 | 0.549 +0.071 −0.086 | 43.26 +2.49 −2.38 | 8.571 +0.159 −0.154 | 372 +16 −17 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.9 yr; T0 2455711.409252 ± 0.005590, P 56.49296970 ± 7.6e-4 d; χ²ᵣ 5.554, scatter 38.26 min (median error 16.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -66670 ± 114000 ms/yr (ΔBIC 1.005).

![O − C of Kepler-1830 b](figures/Kepler-1830_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1830 b folded, Kepler](figures/Kepler-1830_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1830 b subtracted; 89,618 points over 1875.84 d, white noise 5950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.20911 d | 342500 | 2.19 | 101.9 | 1 | residue (1 transit with data; odd/even depths differ by 82.5σ (16183 and 342406 ppm): an eclipsing binary at 192.4182 d?) |
| 74.98608 d | 292900 | 2.98 | 101.6 | 1 | residue (1 transit with data) |
| 92.34513 d | 59450 | 2.92 | 57.24 | 3 | residue (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 3986.6) |
| 61.56342 d | 59450 | 2.92 | 57.24 | 3 | residue (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 3986.6) |
| 93.83522 d | 39610 | 5.77 | 53.01 | 3 | threshold (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 3131.6) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1830 b subtracted; 52,096 points over 1470.42 d, white noise 139.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.909942 d | 18.44 | 14.1 | 7.654 | 582 | threshold |
| 3.820191 d | 21.82 | 13.1 | 6.153 | 291 | alias |
| 7.640578 d | 26.42 | 12.7 | 5.298 | 148 | alias |
| 16.89393 d | 66.31 | 3.32 | 5.2 | 59 | candidate |
| 1.876695 d | 16.94 | 7.41 | 5.199 | 583 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

