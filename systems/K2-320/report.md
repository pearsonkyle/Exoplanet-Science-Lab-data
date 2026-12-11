# K2-320

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281748980 | 3 | 2 min | 46,504 | 2459527 to 2460286 |
| K2 | ktwo201796690 | 1 | 29 min | 3,420 | 2457906 to 2457985 |

## K2-320 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| K2 | 36 | folded (SNR 24.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 40 transits folded at one period: T0 2457946.50243 ± 0.000874, P 1.9945404 ± 0.0000761 d, 5790 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-320 b subtracted; 46,345 points over 758.841 d, white noise 35840 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.994477 d | 9531 | 0.761 | 6.491 | 33 | residue |
| 10.96531 d | 15910 | 1.46 | 6.154 | 6 | candidate |
| 10.6925 d | 19490 | 0.661 | 5.706 | 7 | candidate (single event: one transit carries 54% of the SNR²) |
| 12.15489 d | 20290 | 0.695 | 5.609 | 6 | candidate (single event: one transit carries 58% of the SNR²) |
| 1.288298 d | 12430 | 0.219 | 5.593 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-320 b subtracted; 3,313 points over 79.3779 d, white noise 1299 ppm; periods 0.5 to 39.689 d; the periodogram's noise floor is SNR 9.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.7069 d | 36280 | 1.97 | 34.84 | 1 | residue (1 transit with data) |
| 24.72772 d | 44340 | 0.692 | 34.58 | 0 |  (0 transits with data) |
| 36.55548 d | 36570 | 2.4 | 34.11 | 1 | residue (1 transit with data) |
| 23.34289 d | 30810 | 2.45 | 33.7 | 1 | residue (1 transit with data; odd/even depths differ by 26.0σ (32938 and 558 ppm): an eclipsing binary at 46.6858 d?) |
| 23.77648 d | 43100 | 0.87 | 33.06 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

