# EPIC 212624936

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 2764004 | 1 | 2 min | 11,370 | 2460775 to 2460799 |
| K2 | ktwo212624936 | 1 | 29 min | 3,287 | 2457218 to 2457296 |

## EPIC 212624936 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| K2 | 111 | not recovered (fold SNR 4.96) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.96; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 212624936 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| K2 | 7 | not recovered (fold SNR 6.72) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.72; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 212624936 b, EPIC 212624936 c subtracted; 11,294 points over 23.7111 d, white noise 7945 ppm; periods 0.5 to 10.521 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5593467 d | 2488 | 0.418 | 4.876 | 28 | unstable |
| 0.7404519 d | 2420 | 0.549 | 4.618 | 20 | candidate |
| 0.8881278 d | 1988 | 0.839 | 4.569 | 19 | candidate |
| 1.259713 d | 3501 | 0.389 | 4.395 | 12 | candidate |
| 0.6193608 d | 2844 | 0.278 | 4.395 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 212624936 b, EPIC 212624936 c subtracted; 3,178 points over 78.4992 d, white noise 243.7 ppm; periods 0.5 to 39.25 d; the periodogram's noise floor is SNR 4.7. Listed: 21.67748 d (1598 ppm, SNR 11.96, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.01701 d | 2786 | 0.94 | 13.14 | 0 | residue (0 transits with data) |
| 21.67748 d | 1598 | 2.7 | 11.96 | 4 | threshold (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 7.2σ (654 and 2421 ppm): an eclipsing binary at 43.3550 d?) |
| 31.16508 d | 2313 | 2.89 | 11.96 | 1 |  (1 transit with data) |
| 22.58045 d | 2631 | 1.67 | 10.93 | 1 |  (1 transit with data) |
| 15.09111 d | 2911 | 1.13 | 10.88 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

