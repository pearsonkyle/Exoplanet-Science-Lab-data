# Kepler-1733

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122781795 | 1 | 2 min | 16,682 | 2460313 to 2460340 |
| Kepler | kplr002574338 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1733 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 143 | folded (SNR 16.8) | — | 0.02337 +0.00161 −0.00158 | 86.37 +0.33 −0.31 | 0.897 +0.022 −0.033 | 14.18 +0.99 −0.92 | 2.461 +0.188 −0.155 | 546 +78 −71 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455691.34803 ± 0.00183, P 9.2296322 ± 0.0000402 d, 417 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1733 b folded, Kepler](figures/Kepler-1733_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1733 b subtracted; 16,574 points over 26.6623 d, white noise 39780 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.484016 d | 10530 | 1.98 | 5.694 | 10 | candidate |
| 4.973708 d | 15680 | 1.48 | 5.032 | 5 | alias |
| 0.6196842 d | 2437 | 7.34 | 4.866 | 39 | candidate |
| 2.978333 d | 12160 | 1.29 | 4.85 | 9 | candidate |
| 1.485681 d | 11190 | 0.871 | 4.775 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1733 b subtracted; 64,578 points over 1459.45 d, white noise 558.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.502469 d | 148.1 | 1.22 | 5.129 | 94 | candidate |
| 1.87678 d | 111 | 0.552 | 5.088 | 0 |  (0 transits with data) |
| 3.022858 d | 118.9 | 0.699 | 4.816 | 0 |  (0 transits with data) |
| 2.096239 d | 77.23 | 1.06 | 4.677 | 103 | candidate |
| 1.14026 d | 81.65 | 0.514 | 4.634 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

