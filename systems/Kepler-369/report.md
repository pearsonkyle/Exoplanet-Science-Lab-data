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

**TESS:** Kepler-369 b, Kepler-369 c subtracted; 70,838 points over 1168.56 d, white noise 19480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Listed: 50.34634 d (69670 ppm, SNR 13.61, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.45886 d | 92650 | 0.489 | 14.96 | 2 | alias (single event: one transit carries 91% of the SNR²) |
| 85.43052 d | 92990 | 0.489 | 14.51 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.4σ (103999 and 48090 ppm): an eclipsing binary at 170.8610 d?) |
| 83.41345 d | 89610 | 0.487 | 14.15 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.7σ (104036 and 36940 ppm): an eclipsing binary at 166.8269 d?) |
| 67.90421 d | 90100 | 0.449 | 14.14 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (39405 and 104498 ppm): an eclipsing binary at 135.8084 d?) |
| 79.08032 d | 87120 | 0.487 | 14.14 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |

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
