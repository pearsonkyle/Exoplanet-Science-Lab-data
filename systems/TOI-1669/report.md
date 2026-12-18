# TOI-1669

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 428679607 | 11 | 2 min | 170,071 | 2458816 to 2460663 |

## TOI-1669 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 90 | folded (SNR 27.5) | — | 0.02147 +0.00046 −0.00039 | 84.64 +0.36 −0.36 | 0.720 +0.025 −0.026 | 7.71 +0.27 −0.26 | 1.935 +0.027 −0.027 | 461 +20 −17 | ok, 89 windows |

TESS: too shallow to time transit by transit; all 112 transits folded at one period: T0 2459738.88399 ± 0.00163, P 2.6800518 ± 0.00000821 d, 428 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 311.6 m/s, mass < 2.136 M Jup (95%), e held.

![TOI-1669 c folded, TESS](figures/TOI-1669_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1669 c subtracted; 169,258 points over 1846.7 d, white noise 808.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.5. Listed: 96.01435 d (4263 ppm, SNR 46.46, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.01435 d | 4263 | 2.18 | 46.46 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, -28.6σ; another planet's transit or a gap's edge?)) |
| 77.56822 d | 3980 | 2.19 | 44.27 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -29.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ (1548 and 3980 ppm): an eclipsing binary at 155.1364 d?) |
| 99.99092 d | 3874 | 2.01 | 42.73 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 30.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.7σ (4020 and 1285 ppm): an eclipsing binary at 199.9818 d?) |
| 84.48133 d | 2931 | 2.01 | 37.57 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 37.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 46.9σ; odd/even depths differ by 46.9σ (7813 and 186 ppm): an eclipsing binary at 168.9627 d?) |
| 97.66074 d | 2719 | 2.18 | 37.56 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 38.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.6σ; odd/even depths differ by 24.7σ (4009 and 234 ppm): an eclipsing binary at 195.3215 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

