# Kepler-1891

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008360640 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1891 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 302 | folded (SNR 17) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 358 transits folded at one period: T0 2455696.21228 ± 0.000784, P 4.0222939 ± 0.00000749 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1891 b subtracted; 64,496 points over 1459.45 d, white noise 220.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.10337 d | 100.3 | 7.12 | 10.38 | 64 | residue (inconsistent depths: χ²/dof 7.1; odd/even depths differ by 3.4σ) |
| 40.20007 d | 138.3 | 7.18 | 10.04 | 31 | alias (inconsistent depths: χ²/dof 6.0) |
| 90.3781 d | 181.9 | 8.32 | 9.403 | 14 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.1) |
| 61.76612 d | 142 | 9.02 | 9.096 | 21 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 11.6; odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (97 and 207 ppm): an eclipsing binary at 123.5322 d?) |
| 4.876897 d | 40.96 | 4.44 | 6.872 | 276 | candidate (inconsistent depths: χ²/dof 2.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

