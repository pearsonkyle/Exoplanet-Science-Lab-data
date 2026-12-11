# Kepler-1015

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63373862 | 10 | 30 min, 10 min, 2 min | 91,291 | 2458683 to 2460559 |
| Kepler | kplr007755636 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1015 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | 64 | 15.6 | 0.01869 +0.00117 −0.00056 | 88.54 +1.07 −1.51 | 0.430 +0.273 −0.304 | 16.89 +1.50 −3.45 | 6.713 +0.123 −0.101 | 349 +45 −21 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 64 times over 3.9 yr; T0 2455784.506658 ± 0.002070, P 16.00489495 ± 8.3e-5 d; χ²ᵣ 3.116, scatter 40.49 min (median error 15.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 25020 ± 14000 ms/yr (ΔBIC -5.755).

![O − C of Kepler-1015 b](figures/Kepler-1015_b_oc.svg)

![Kepler-1015 b folded, Kepler](figures/Kepler-1015_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1015 b subtracted; 90,846 points over 1875.84 d, white noise 2589 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.85263 d | 68200 | 0.439 | 25.57 | 0 |  (0 transits with data) |
| 61.23509 d | 68200 | 0.439 | 25.57 | 0 |  (0 transits with data) |
| 95.37313 d | 25070 | 0.439 | 16.08 | 1 |  (1 transit with data) |
| 78.73105 d | 22610 | 0.439 | 14.61 | 1 |  (1 transit with data) |
| 84.9792 d | 14420 | 0.439 | 12.72 | 1 |  (1 transit with data; odd/even depths differ by 9.9σ (21958 and 3823 ppm): an eclipsing binary at 169.9584 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1015 b subtracted; 65,039 points over 1470.42 d, white noise 96.87 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.044573 d | 18.14 | 9.73 | 5.871 | 1311 | candidate (inconsistent depths: χ²/dof 1.3) |
| 10.10767 d | 48.02 | 11.3 | 5.326 | 134 | candidate (inconsistent depths: χ²/dof 1.6) |
| 13.42679 d | 45.84 | 14.6 | 5.133 | 105 | candidate |
| 5.053381 d | 33.22 | 9.74 | 4.928 | 271 | alias (inconsistent depths: χ²/dof 1.3) |
| 9.693766 d | 42.76 | 11.1 | 4.836 | 139 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

