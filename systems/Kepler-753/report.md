# Kepler-753

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351056774 | 1 | 2 min | 17,109 | 2460313 to 2460340 |
| Kepler | kplr002715135 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-753 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 229 | folded (SNR 47.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455696.25920 ± 0.00154, P 5.7477166 ± 0.000021 d, 699 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-753 b subtracted; 16,998 points over 26.6623 d, white noise 13840 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.256824 d | 8371 | 0.512 | 5.635 | 7 | candidate |
| 8.52176 d | 7909 | 0.992 | 5.586 | 4 | candidate |
| 9.610553 d | 10490 | 0.713 | 5.559 | 3 | candidate |
| 0.884489 d | 5945 | 0.275 | 5.547 | 26 | candidate |
| 1.129294 d | 6478 | 0.268 | 5.25 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-753 b subtracted; 64,548 points over 1459.45 d, white noise 320.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9681806 d | 27.87 | 6.63 | 10.26 | 1397 | threshold |
| 0.9828028 d | 27.03 | 4.31 | 7.462 | 1367 | threshold (inconsistent depths: χ²/dof 1.3) |
| 1.936547 d | 41.29 | 3.04 | 6.644 | 692 | alias (inconsistent depths: χ²/dof 1.2) |
| 2.94857 d | 39.6 | 4.49 | 6.477 | 458 | candidate (inconsistent depths: χ²/dof 1.4) |
| 7.370862 d | 66.38 | 4.11 | 6.46 | 182 | candidate (one transit deviates (epoch 139, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

