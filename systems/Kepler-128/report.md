# Kepler-128

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123490545 | 9 | 30 min, 2 min | 117,752 | 2458683 to 2460533 |
| Kepler | kplr008077137 | 40 | 59 s, 29 min | 1,428,465 | 2454954 to 2456424 |

## Kepler-128 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 15.9) | — | 0.00798 +0.00047 −0.00053 | 87.16 +0.27 −0.19 | 0.807 +0.034 −0.056 | 16.26 +0.64 −0.62 | 4.286 +0.445 −0.300 | 64 +8 −8 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455687.99578 ± 0.00356, P 15.0896733 ± 0.000127 d, 52.1 ppm in the fold.

Kepler fit: 43 of 85 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-128 b folded, Kepler](figures/Kepler-128_b_kepler_fold.svg)

## Kepler-128 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 13) | — | 0.00630 +0.00047 −0.00039 | 88.99 +0.63 −0.62 | 0.378 +0.217 −0.233 | 21.43 +0.84 −0.76 | 7.493 +0.543 −0.866 | 40 +6 −5 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455693.26318 ± 0.0038, P 22.8042431 ± 0.000204 d, 48.5 ppm in the fold.

Kepler fit: 29 of 58 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-128 c folded, Kepler](figures/Kepler-128_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-128 b, Kepler-128 c subtracted; 117,219 points over 1849.75 d, white noise 1641 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.14559 d | 2028 | 4.6 | 14.83 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?)) |
| 93.49832 d | 1736 | 3.88 | 12.85 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 11, 4.8σ; another planet's transit or a gap's edge?)) |
| 67.9981 d | 1739 | 3.88 | 12.84 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 15, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 7.6σ (3066 and 855 ppm): an eclipsing binary at 135.9962 d?) |
| 91.51359 d | 2070 | 3.03 | 12.69 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, -5.0σ; another planet's transit or a gap's edge?)) |
| 95.19107 d | 1298 | 4.13 | 12.64 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 6.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-128 b, Kepler-128 c subtracted; 1,423,446 points over 1470.44 d, white noise 240.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.72163 d | 31.56 | 7.69 | 6.876 | 25 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 13, 8.5σ; another planet's transit or a gap's edge?)) |
| 80.31291 d | 48.1 | 5.25 | 6.761 | 14 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 8, 6.7σ; another planet's transit or a gap's edge?)) |
| 15.08467 d | 20.04 | 4.69 | 6.654 | 83 | residue (inconsistent depths: χ²/dof 1.9) |
| 30.16463 d | 24.72 | 5.7 | 6.393 | 42 | residue |
| 12.07301 d | 18.65 | 3.55 | 6.075 | 105 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

