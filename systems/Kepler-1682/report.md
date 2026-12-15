# Kepler-1682

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004473226 | 8 | 29 min | 29,654 | 2455003 to 2456424 |

## Kepler-1682 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 44 | folded (SNR 17.7) | — | 0.02397 +0.00080 −0.00077 | 89.47 +0.35 −0.33 | 0.270 +0.156 −0.174 | 29.63 +1.17 −1.44 | 3.755 +0.099 −0.103 | 575 +39 −36 | ok, 44 windows |

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455710.11198 ± 0.0033, P 14.8334121 ± 0.000119 d, 593 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1682 b folded, Kepler](figures/Kepler-1682_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1682 b subtracted; 29,541 points over 1421.19 d, white noise 552 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.39149 d | 460.7 | 4.48 | 7.668 | 12 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 12, 5.9σ; another planet's transit or a gap's edge?)) |
| 57.60716 d | 577.8 | 2.52 | 6.721 | 11 | alias (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 4.8σ; odd/even depths differ by 4.4σ (73 and 877 ppm): an eclipsing binary at 115.2143 d?) |
| 96.51656 d | 535 | 3.99 | 6.602 | 7 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 9, 4.2σ; another planet's transit or a gap's edge?)) |
| 89.10016 d | 451.4 | 5.86 | 6.565 | 7 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 10, 3.9σ; another planet's transit or a gap's edge?)) |
| 67.68406 d | 645.5 | 2.69 | 6.409 | 8 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

