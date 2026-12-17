# Kepler-684

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122607324 | 1 | 2 min | 16,809 | 2460313 to 2460340 |
| Kepler | kplr003114167 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-684 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | folded (SNR 46.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 214 transits folded at one period: T0 2455694.14774 ± 0.00164, P 6.7702816 ± 0.0000264 d, 1140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-684 b subtracted; 16,701 points over 26.6623 d, white noise 42190 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.65976 d | 31660 | 1.21 | 5.498 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.7936894 d | 15150 | 0.289 | 5.02 | 30 | candidate |
| 4.450513 d | 17210 | 1.05 | 4.839 | 6 | candidate |
| 4.080766 d | 14450 | 1.73 | 4.715 | 5 | candidate |
| 1.766989 d | 12260 | 0.77 | 4.573 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-684 b subtracted; 64,590 points over 1459.45 d, white noise 615.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.455146 d | 231.1 | 0.396 | 6.126 | 0 |  (0 transits with data) |
| 2.253198 d | 132.4 | 0.682 | 5.703 | 0 |  (0 transits with data) |
| 1.148453 d | 147.5 | 0.275 | 5.636 | 0 |  (0 transits with data) |
| 3.666485 d | 208 | 0.439 | 5.628 | 0 |  (0 transits with data) |
| 2.147527 d | 107.5 | 0.896 | 5.412 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

