# Kepler-369

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26961231 | 8 | 10 min, 3 min, 2 min | 71,140 | 2459391 to 2460559 |
| Kepler | kplr010670119 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-369 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | not recovered (fold SNR 3.89) | — | — | — | — | — | — | — | not run |
| Kepler | 408 | folded (SNR 27.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 447 transits folded at one period: T0 2455804.70070 ± 0.000941, P 2.7327770 ± 0.00000719 d, 504 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-369 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 27.8) | — | 0.02871 +0.00067 −0.00070 | 89.39 +0.12 −0.11 | 0.463 +0.069 −0.083 | 43.19 +1.64 −1.65 | 2.417 +0.050 −0.047 | 824 +39 −39 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 83 transits folded at one period: T0 2455803.50012 ± 0.00205, P 14.8714780 ± 0.0000853 d, 808 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-369 c folded, Kepler](figures/Kepler-369_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-369 b, Kepler-369 c subtracted; 70,830 points over 1168.56 d, white noise 19580 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Listed: 50.3463 d (70670 ppm, SNR 14.55, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.45888 d | 99240 | 0.487 | 16.04 | 1 | alias (1 transit with data; odd/even depths differ by 3.1σ (109886 and 62823 ppm): an eclipsing binary at 174.9178 d?) |
| 85.43051 d | 98110 | 0.487 | 15.62 | 1 | alias (1 transit with data; odd/even depths differ by 3.9σ (109891 and 48017 ppm): an eclipsing binary at 170.8610 d?) |
| 67.90287 d | 89820 | 0.528 | 15.42 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (41072 and 105273 ppm): an eclipsing binary at 135.8057 d?) |
| 79.08133 d | 90350 | 0.528 | 15.4 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 83.41291 d | 89460 | 0.528 | 15.29 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 4, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (105201 and 36564 ppm): an eclipsing binary at 166.8258 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-369 b, Kepler-369 c subtracted; 54,757 points over 1238.54 d, white noise 491.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.61888 d | 416.9 | 0.925 | 6.806 | 0 |  (0 transits with data) |
| 76.54695 d | 214.6 | 7.63 | 5.929 | 15 | residue |
| 1.023091 d | 145.2 | 0.208 | 5.661 | 0 |  (0 transits with data) |
| 6.573801 d | 93.56 | 2.92 | 5.421 | 172 | candidate |
| 1.931283 d | 102.9 | 0.672 | 5.304 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

