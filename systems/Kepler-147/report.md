# Kepler-147

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121458206 | 6 | 30 min, 10 min, 2 min | 62,588 | 2458683 to 2460533 |
| Kepler | kplr003942670 | 16 | 29 min, 59 s | 120,396 | 2454965 to 2456424 |

## Kepler-147 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 9.89) | — | 0.00976 +0.00049 −0.00080 | 87.33 +0.63 −0.28 | 0.712 +0.050 −0.131 | 15.16 +0.68 −0.58 | 4.514 +0.631 −0.267 | 95 +10 −15 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455690.00416 ± 0.00457, P 12.6108823 ± 0.000137 d, 77 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-147 b folded, Kepler](figures/Kepler-147_b_kepler_fold.svg)

## Kepler-147 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 20.3) | — | 0.01473 +0.00045 −0.00054 | 88.92 +0.22 −0.17 | 0.555 +0.060 −0.103 | 29.27 +1.21 −1.23 | 7.386 +0.459 −0.194 | 217 +14 −16 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455706.08030 ± 0.00649, P 33.4166069 ± 0.000515 d, 196 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-147 c folded, Kepler](figures/Kepler-147_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-147 b, Kepler-147 c subtracted; 62,261 points over 1849.77 d, white noise 6111 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.03808 d | 199900 | 0.388 | 40.19 | 0 | residue (0 transits with data) |
| 60.69206 d | 199900 | 0.388 | 40.19 | 0 | residue (0 transits with data) |
| 76.38469 d | 197800 | 0.388 | 39.96 | 0 | residue (0 transits with data) |
| 89.24843 d | 197700 | 0.388 | 39.85 | 1 | residue (1 transit with data) |
| 54.08536 d | 197700 | 0.388 | 39.85 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-147 b, Kepler-147 c subtracted; 119,903 points over 1459.46 d, white noise 201.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.4547 d | 75.69 | 4.14 | 5.953 | 36 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 37, 7.6σ; another planet's transit or a gap's edge?)) |
| 27.06174 d | 101.3 | 1.92 | 5.945 | 43 | alias |
| 88.60864 d | 121.1 | 4.44 | 5.87 | 13 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 14, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (39 and 224 ppm): an eclipsing binary at 177.2173 d?) |
| 81.83401 d | 141.7 | 2.8 | 5.67 | 14 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 15, 5.4σ; another planet's transit or a gap's edge?)) |
| 8.61386 d | 57.12 | 1.42 | 5.169 | 122 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

