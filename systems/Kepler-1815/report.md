# Kepler-1815

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239273090 | 2 | 2 min | 35,222 | 2460507 to 2460559 |
| Kepler | kplr008126558 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1815 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.1) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 17.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455688.62850 ± 0.00163, P 12.1914404 ± 0.0000473 d, 543 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1815 b subtracted; 35,057 points over 52.6542 d, white noise 35770 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.05786 d | 14330 | 4.49 | 7.004 | 3 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 2, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (24542 and 9965 ppm): an eclipsing binary at 32.1157 d?) |
| 26.2556 d | 17600 | 3.98 | 6.722 | 2 | candidate (single event: one transit carries 90% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (8968 and 26559 ppm): an eclipsing binary at 52.5112 d?) |
| 11.40225 d | 8409 | 7.54 | 6.179 | 5 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 8.03541 d | 9801 | 3.1 | 5.576 | 6 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 2, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (4176 and 15986 ppm): an eclipsing binary at 16.0708 d?) |
| 2.655062 d | 9247 | 0.929 | 5.181 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1815 b subtracted; 64,592 points over 1459.45 d, white noise 538.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.13374 d | 234.8 | 0.923 | 5.918 | 0 |  (0 transits with data) |
| 3.660547 d | 134.9 | 1.03 | 5.881 | 41 | candidate |
| 5.05757 d | 129.9 | 1.35 | 5.546 | 195 | candidate |
| 4.332902 d | 71.81 | 3.56 | 5.468 | 311 | alias |
| 1.461006 d | 74.17 | 1.14 | 5.434 | 276 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

