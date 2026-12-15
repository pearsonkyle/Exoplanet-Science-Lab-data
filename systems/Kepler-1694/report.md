# Kepler-1694

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138425797 | 8 | 2 min | 147,537 | 2459391 to 2460559 |
| Kepler | kplr005106313 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1694 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 14.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 300 transits folded at one period: T0 2455693.26747 ± 0.00158, P 3.8952066 ± 0.0000146 d, 151 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1694 b subtracted; 146,992 points over 1168.55 d, white noise 20550 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.19371 d | 11680 | 4.65 | 7.883 | 2 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 12, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (7357 and 18183 ppm): an eclipsing binary at 148.3874 d?) |
| 66.93998 d | 16520 | 1.32 | 7.644 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 44.34606 d | 13070 | 3.05 | 7.505 | 2 | candidate (single event: one transit carries 87% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (18460 and 7675 ppm): an eclipsing binary at 88.6921 d?) |
| 82.39027 d | 11030 | 2.6 | 7.396 | 3 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 11, 3.2σ; another planet's transit or a gap's edge?)) |
| 0.8366686 d | 1443 | 1.51 | 6.5 | 246 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1694 b subtracted; 51,636 points over 1459.45 d, white noise 283.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.712145 d | 116 | 0.33 | 5.906 | 0 |  (0 transits with data) |
| 3.648194 d | 125.1 | 0.395 | 5.862 | 0 |  (0 transits with data) |
| 86.87893 d | 311 | 1.5 | 5.68 | 11 | alias |
| 9.553077 d | 81.02 | 2.07 | 5.451 | 111 | candidate |
| 0.5329896 d | 63.39 | 0.178 | 5.346 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

