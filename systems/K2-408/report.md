# K2-408

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 432247186 | 1 | 2 min | 12,458 | 2460775 to 2460800 |
| K2 | ktwo249816490 | 1 | 29 min | 3,595 | 2457990 to 2458077 |

## K2-408 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| K2 | 5 | folded (SNR 7.75) | — | 0.01945 +0.00133 −0.00138 | 89.56 +0.30 −0.49 | 0.279 +0.251 −0.189 | 35.11 +3.84 −4.53 | 4.349 +0.493 −0.403 | 378 +54 −52 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2458033.52863 ± 0.00437, P 20.9486506 ± 0.00363 d, 427 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-408 b folded, K2](figures/K2-408_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-408 b subtracted; 12,388 points over 24.2438 d, white noise 2141 ppm; periods 0.5 to 11.645 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.373518 d | 1782 | 0.616 | 5.457 | 3 | candidate |
| 3.249969 d | 1800 | 0.336 | 5.272 | 5 | candidate |
| 0.5245977 d | 1079 | 0.13 | 4.956 | 32 | candidate |
| 1.475638 d | 990.7 | 0.425 | 4.856 | 11 | candidate |
| 2.499457 d | 1337 | 0.432 | 4.85 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-408 b subtracted; 3,456 points over 87.2438 d, white noise 95.43 ppm; periods 0.5 to 42.413 d; the periodogram's noise floor is SNR 7.2. Listed: 36.24085 d (2776 ppm, SNR 32.17, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.24085 d | 2776 | 3.76 | 32.17 | 2 | threshold (single event: one transit carries 51% of the SNR²) |
| 35.36995 d | 1879 | 3.43 | 28.53 | 3 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 167.7; odd/even transits offset by -102.3 min (64.0σ): an eccentric eclipsing binary at 70.7399 d?) |
| 31.22505 d | 4028 | 2.35 | 27.91 | 1 | threshold (1 transit with data) |
| 17.79475 d | 4072 | 1.44 | 27.88 | 1 | threshold (1 transit with data) |
| 23.89185 d | 4386 | 1.81 | 27.28 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

