# Kepler-1903

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417655814 | 5 | 2 min | 81,797 | 2460368 to 2460584 |
| Kepler | kplr012406807 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1903 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 8.51) | — | 0.01340 +0.00078 −0.00078 | 89.44 +0.39 −0.50 | 0.221 +0.177 −0.154 | 22.22 +1.09 −1.19 | 5.722 +0.280 −0.250 | 180 +22 −20 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455695.41212 ± 0.00696, P 17.0680101 ± 0.000282 d, 164 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1903 b folded, Kepler](figures/Kepler-1903_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1903 b subtracted; 81,345 points over 216.64 d, white noise 41030 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.43524 d | 13200 | 4.31 | 5.943 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 10.05973 d | 8507 | 2.56 | 5.773 | 9 | candidate |
| 6.293058 d | 9204 | 1.09 | 5.719 | 19 | candidate |
| 0.6422003 d | 5889 | 0.272 | 5.634 | 177 | candidate |
| 16.1895 d | 11080 | 1.77 | 5.611 | 7 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1903 b subtracted; 64,601 points over 1459.45 d, white noise 501.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.21739 d | 233.8 | 1.27 | 5.638 | 43 | unstable |
| 10.91389 d | 182.8 | 1.27 | 5.534 | 65 | candidate |
| 4.514404 d | 138.6 | 0.833 | 5.342 | 0 |  (0 transits with data) |
| 7.906966 d | 74.24 | 4.94 | 5.218 | 166 | candidate |
| 9.108523 d | 191.7 | 0.798 | 5.117 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

