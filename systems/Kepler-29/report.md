# Kepler-29

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273875635 | 5 | 2 min | 86,612 | 2460313 to 2460559 |
| Kepler | kplr010358759 | 23 | 29 min, 59 s | 652,395 | 2454965 to 2456424 |

## Kepler-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 35) | — | 0.02856 +0.00085 −0.00080 | 88.83 +0.32 −0.25 | 0.475 +0.078 −0.115 | 23.20 +1.10 −0.98 | 3.114 +0.093 −0.107 | 815 +49 −45 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455696.12343 ± 0.00243, P 10.3393647 ± 0.0000597 d, 858 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-29 b folded, Kepler](figures/Kepler-29_b_kepler_fold.svg)

## Kepler-29 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.04) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 24) | — | 0.02369 +0.00063 −0.00060 | 89.69 +0.22 −0.33 | 0.141 +0.151 −0.098 | 26.48 +0.89 −0.98 | 3.840 +0.167 −0.111 | 561 +30 −28 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455696.03835 ± 0.00271, P 13.2866147 ± 0.0000854 d, 648 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-29 c folded, Kepler](figures/Kepler-29_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-29 b, Kepler-29 c subtracted; 86,173 points over 246.344 d, white noise 32130 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.52351 d | 23450 | 3.23 | 7.747 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 14.10146 d | 8907 | 2.54 | 6.744 | 9 | unstable (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 6.8) |
| 24.4704 d | 11600 | 3.09 | 6.51 | 4 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (6497 and 18166 ppm): an eclipsing binary at 48.9408 d?) |
| 25.68006 d | 12680 | 2.53 | 6.373 | 4 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 3.9σ; another planet's transit or a gap's edge?)) |
| 7.038132 d | 5035 | 3.57 | 6.298 | 17 | candidate (one transit deviates (epoch 9, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-29 b, Kepler-29 c subtracted; 650,696 points over 1459.46 d, white noise 583.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.29083 d | 209.7 | 2.71 | 7.248 | 69 | residue (inconsistent depths: χ²/dof 2.1) |
| 26.58398 d | 300.6 | 2.17 | 6.515 | 33 | residue |
| 6.645846 d | 125.4 | 2.78 | 6.197 | 135 | residue (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 4.6σ; odd/even depths differ by 3.8σ (63 and 217 ppm): an eclipsing binary at 13.2917 d?) |
| 5.600333 d | 268.8 | 0.461 | 5.95 | 78 | alias |
| 20.66961 d | 208.3 | 2.17 | 5.236 | 45 | residue (one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

