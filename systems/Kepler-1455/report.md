# Kepler-1455

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27014562 | 10 | 10 min, 3 min, 2 min | 109,649 | 2459420 to 2460584 |
| Kepler | kplr012066569 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1455 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 14.5) | — | 0.03016 +0.00099 −0.00111 | 89.60 +0.05 −0.05 | 0.604 +0.051 −0.059 | 86.04 +3.78 −3.47 | 3.641 +0.115 −0.102 | 909 +60 −66 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455679.89504 ± 0.00312, P 49.2768003 ± 0.000365 d, 817 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1455 b folded, Kepler](figures/Kepler-1455_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1455 b subtracted; 109,101 points over 1164.34 d, white noise 31660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.73491 d | 28150 | 5.45 | 7.995 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 4, 3.1σ; another planet's transit or a gap's edge?)) |
| 82.07211 d | 32330 | 1.43 | 7.236 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 92.15441 d | 35120 | 2.78 | 7.018 | 3 | candidate (single event: one transit carries 83% of the SNR²) |
| 88.72318 d | 22910 | 5.95 | 6.917 | 3 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 4, 4.0σ; another planet's transit or a gap's edge?)) |
| 59.14879 d | 22910 | 5.95 | 6.917 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 6, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 3.8σ (15592 and 40455 ppm): an eclipsing binary at 118.2976 d?; odd/even transits offset by 122.0 min (3.5σ): an eccentric eclipsing binary at 118.2976 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1455 b subtracted; 64,568 points over 1459.45 d, white noise 672.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.64915 d | 885.3 | 1.93 | 6.827 | 8 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 5, 4.5σ; another planet's transit or a gap's edge?)) |
| 85.91035 d | 494.4 | 3.3 | 6.621 | 17 | candidate (inconsistent depths: χ²/dof 5.4) |
| 11.36905 d | 207.5 | 2.08 | 5.887 | 116 | candidate |
| 25.54413 d | 267.9 | 2.73 | 5.799 | 51 | candidate |
| 28.01784 d | 256.6 | 3.06 | 5.782 | 50 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

