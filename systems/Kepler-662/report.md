# Kepler-662

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 407002705 | 3 | 2 min | 46,626 | 2460480 to 2460559 |
| Kepler | kplr010662202 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-662 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 27.9) | — | 0.02711 +0.00058 −0.00063 | 89.05 +0.10 −0.10 | 0.683 +0.037 −0.044 | 41.22 +1.96 −1.95 | 3.086 +0.046 −0.050 | 735 +32 −34 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455698.19950 ± 0.00264, P 21.6770322 ± 0.000136 d, 637 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-662 b folded, Kepler](figures/Kepler-662_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-662 b subtracted; 46,367 points over 79.3182 d, white noise 25330 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.78608 d | 22390 | 0.518 | 6.297 | 4 | alias |
| 12.91192 d | 17050 | 1.01 | 6.151 | 4 | alias (single event: one transit carries 71% of the SNR²) |
| 16.21862 d | 15130 | 0.999 | 5.899 | 4 | alias (single event: one transit carries 72% of the SNR²) |
| 15.38801 d | 14620 | 1.06 | 5.852 | 4 | candidate (single event: one transit carries 75% of the SNR²) |
| 21.53647 d | 13120 | 1.47 | 5.801 | 4 | residue (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-662 b subtracted; 64,536 points over 1459.45 d, white noise 394.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.51664 d | 183.6 | 2.57 | 8.904 | 90 | threshold |
| 5.044063 d | 158.2 | 0.98 | 8.239 | 0 | threshold (0 transits with data) |
| 10.08824 d | 216.1 | 0.967 | 7.816 | 0 | alias (0 transits with data) |
| 2.522039 d | 93.41 | 1.07 | 7.122 | 98 | alias (odd/even depths differ by 4.2σ (41 and 151 ppm): an eclipsing binary at 5.0441 d?) |
| 20.17643 d | 265.5 | 0.912 | 6.715 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

