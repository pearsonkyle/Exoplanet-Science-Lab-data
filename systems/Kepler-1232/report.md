# Kepler-1232

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351190880 | 4 | 2 min | 68,056 | 2460368 to 2460584 |
| Kepler | kplr011360805 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1232 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.28) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 15.6) | — | 0.01650 +0.00066 −0.00071 | 89.42 +0.35 −0.27 | 0.428 +0.147 −0.241 | 42.26 +3.30 −3.75 | 4.450 +0.163 −0.122 | 272 +22 −23 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455696.92231 ± 0.00382, P 26.7839056 ± 0.000243 d, 259 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1232 b folded, Kepler](figures/Kepler-1232_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1232 b subtracted; 67,717 points over 216.64 d, white noise 22440 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.62. Listed: 52.79641 d (15950 ppm, SNR 9.093, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.59702 d | 14260 | 3.56 | 9.212 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 52.79641 d | 15950 | 3.56 | 9.093 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 42.93554 d | 14810 | 3.54 | 7.926 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 57.25082 d | 14580 | 3.51 | 7.857 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 13.20025 d | 8492 | 3.36 | 7.506 | 5 | alias (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (3524 and 11988 ppm): an eclipsing binary at 26.4005 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1232 b subtracted; 64,561 points over 1459.45 d, white noise 308.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Listed: 57.38915 d (261.4 ppm, SNR 9.521, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.38915 d | 261.4 | 3.25 | 9.521 | 25 | threshold |
| 28.69463 d | 123.9 | 3.27 | 6.341 | 48 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 7.1σ; odd/even depths differ by 6.4σ (11 and 264 ppm): an eclipsing binary at 57.3893 d?) |
| 19.12924 d | 113.6 | 2.62 | 6.317 | 71 | alias (one transit deviates (epoch 57, 3.0σ; another planet's transit or a gap's edge?)) |
| 41.15645 d | 175.7 | 2.08 | 5.897 | 32 | candidate |
| 8.720844 d | 115 | 0.931 | 5.575 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

