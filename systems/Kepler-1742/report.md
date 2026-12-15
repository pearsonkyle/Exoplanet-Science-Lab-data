# Kepler-1742

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158326424 | 5 | 2 min | 81,626 | 2460313 to 2460559 |
| Kepler | kplr008742590 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1742 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 20.4) | — | 0.02434 +0.00105 −0.00099 | 89.22 +0.05 −0.05 | 0.906 +0.011 −0.013 | 66.37 +3.56 −3.18 | 2.718 +0.096 −0.081 | 592 +52 −47 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455716.99526 ± 0.00215, P 49.4780426 ± 0.000253 d, 436 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1742 b folded, Kepler](figures/Kepler-1742_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1742 b subtracted; 81,189 points over 246.344 d, white noise 12350 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.850568 d | 1956 | 2.62 | 5.936 | 22 | candidate |
| 42.95364 d | 6193 | 2.86 | 5.765 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 13.65625 d | 5869 | 1.16 | 5.752 | 6 | candidate (single event: one transit carries 55% of the SNR²) |
| 39.68883 d | 4857 | 3.1 | 5.698 | 3 | alias (single event: one transit carries 58% of the SNR²) |
| 20.24993 d | 7550 | 0.751 | 5.552 | 5 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1742 b subtracted; 64,569 points over 1459.45 d, white noise 225 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.8855 d | 208.2 | 0.972 | 6.397 | 0 |  (0 transits with data) |
| 37.09325 d | 92.59 | 3.8 | 5.847 | 34 | residue |
| 9.440019 d | 85.41 | 1.02 | 5.673 | 19 | candidate |
| 1.460387 d | 34.86 | 0.895 | 5.577 | 0 |  (0 transits with data) |
| 1.253254 d | 46.36 | 0.427 | 5.55 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

