# Kepler-1895

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26493559 | 2 | 2 min | 33,667 | 2460507 to 2460559 |
| Kepler | kplr011137180 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1895 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 12.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 238 transits folded at one period: T0 2455696.74988 ± 0.00117, P 6.0703238 ± 0.0000169 d, 257 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1895 b subtracted; 33,505 points over 52.654 d, white noise 25110 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.225225 d | 12850 | 0.606 | 5.587 | 9 | residue |
| 0.7725668 d | 4390 | 0.685 | 5.278 | 61 | candidate |
| 1.501767 d | 7363 | 0.466 | 5.212 | 31 | candidate |
| 1.895318 d | 9687 | 0.327 | 5.131 | 25 | alias |
| 1.546324 d | 5645 | 0.768 | 5.036 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1895 b subtracted; 64,567 points over 1459.45 d, white noise 424.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.38465 d | 439.6 | 2.29 | 7.579 | 15 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.7) |
| 80.95729 d | 343.1 | 2.91 | 7.08 | 17 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (517 and 157 ppm): an eclipsing binary at 161.9146 d?) |
| 3.203669 d | 52.83 | 3.51 | 6.019 | 420 | candidate (inconsistent depths: χ²/dof 1.6) |
| 1.252426 d | 62.18 | 1.02 | 5.91 | 70 | candidate |
| 5.361707 d | 57.38 | 4.62 | 5.835 | 248 | candidate (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

