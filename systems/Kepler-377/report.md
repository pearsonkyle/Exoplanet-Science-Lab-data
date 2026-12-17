# Kepler-377

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184015535 | 8 | 30 min, 10 min, 2 min | 85,144 | 2458683 to 2460559 |
| Kepler | kplr003661886 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-377 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 13.4) | — | 0.01202 +0.00045 −0.00055 | 87.82 +0.21 −0.17 | 0.722 +0.034 −0.047 | 19.02 +0.74 −0.75 | 3.558 +0.151 −0.120 | 144 +11 −13 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455695.54335 ± 0.00309, P 12.5095478 ± 0.0000917 d, 124 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-377 b folded, Kepler](figures/Kepler-377_b_kepler_fold.svg)

## Kepler-377 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 19.3) | — | 0.01536 +0.00037 −0.00040 | 88.94 +0.13 −0.13 | 0.589 +0.047 −0.053 | 31.84 +1.29 −1.22 | 5.362 +0.085 −0.089 | 236 +11 −12 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455694.90759 ± 0.00472, P 27.0143448 ± 0.000302 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-377 c folded, Kepler](figures/Kepler-377_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-377 b, Kepler-377 c subtracted; 84,728 points over 1875.84 d, white noise 7567 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.53384 d | 282200 | 3.74 | 94.18 | 1 | threshold (1 transit with data) |
| 80.25373 d | 90360 | 2.95 | 51.01 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 62.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 73.4σ; odd/even depths differ by 73.6σ (8535 and 298721 ppm): an eclipsing binary at 160.5075 d?) |
| 63.96315 d | 72410 | 3.52 | 48.82 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 68.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.9σ; odd/even depths differ by 79.8σ (5955 and 286052 ppm): an eclipsing binary at 127.9263 d?) |
| 98.85215 d | 72410 | 3.52 | 48.82 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 68.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.9σ; odd/even depths differ by 79.8σ (5955 and 286051 ppm): an eclipsing binary at 197.7043 d?) |
| 93.03414 d | 66400 | 3.52 | 46.56 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 70.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-377 b, Kepler-377 c subtracted; 51,642 points over 1459.41 d, white noise 200.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.44808 d | 149.6 | 3.61 | 5.728 | 10 | candidate |
| 4.508032 d | 55.85 | 1.1 | 5.597 | 51 | candidate |
| 6.170477 d | 57.54 | 1.29 | 5.373 | 105 | candidate |
| 2.254014 d | 33.53 | 1.33 | 5.255 | 330 | alias |
| 2.091915 d | 33.35 | 1.2 | 5.141 | 215 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

