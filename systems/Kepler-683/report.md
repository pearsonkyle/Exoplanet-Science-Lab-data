# Kepler-683

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137149476 | 1 | 2 min | 16,661 | 2460313 to 2460340 |
| Kepler | kplr002713049 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-683 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 530 | folded (SNR 33.8) | — | 0.01732 +0.00044 −0.00040 | 88.10 +1.16 −1.11 | 0.266 +0.142 −0.159 | 8.06 +0.27 −0.35 | 2.356 +0.053 −0.049 | 300 +16 −14 | ok, 410 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 567 transits folded at one period: T0 2455693.33276 ± 0.00207, P 2.5391804 ± 0.0000125 d, 314 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-683 b folded, Kepler](figures/Kepler-683_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-683 b subtracted; 16,553 points over 26.6623 d, white noise 22470 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5166298 d | 9592 | 0.196 | 5.788 | 45 | candidate |
| 0.9012682 d | 7489 | 0.424 | 4.941 | 25 | candidate |
| 0.9961798 d | 7231 | 0.483 | 4.859 | 23 | candidate |
| 0.5809964 d | 5021 | 0.537 | 4.702 | 40 | candidate |
| 2.492142 d | 6284 | 1.4 | 4.634 | 9 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-683 b subtracted; 64,562 points over 1459.45 d, white noise 420.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.893518 d | 107.5 | 0.989 | 5.344 | 7 | candidate |
| 1.288044 d | 75.21 | 0.441 | 4.917 | 0 |  (0 transits with data) |
| 2.133205 d | 86.34 | 0.566 | 4.902 | 0 |  (0 transits with data) |
| 2.284608 d | 87.96 | 0.577 | 4.899 | 0 |  (0 transits with data) |
| 2.327179 d | 66.61 | 0.912 | 4.631 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

