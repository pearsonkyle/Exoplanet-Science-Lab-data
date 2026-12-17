# Kepler-1921

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239287963 | 9 | 30 min, 10 min, 2 min | 84,880 | 2458683 to 2460559 |
| Kepler | kplr009117416 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1921 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.83) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 17.3) | — | 0.01081 +0.00041 −0.00038 | 87.63 +0.35 −0.31 | 0.711 +0.046 −0.073 | 17.23 +1.10 −1.12 | 6.417 +0.281 −0.242 | 117 +9 −8 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455679.66731 ± 0.00544, P 20.0347805 ± 0.000392 d, 100 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1921 b folded, Kepler](figures/Kepler-1921_b_kepler_fold.svg)

## Kepler-1921 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 74 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 433 | folded (SNR 14.1) | — | 0.00680 +0.00027 −0.00027 | 82.47 +1.36 −1.31 | 0.659 +0.064 −0.081 | 5.04 +0.35 −0.35 | 3.693 +0.157 −0.124 | 46 +4 −4 | ok, 424 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 461 transits folded at one period: T0 2455687.70518 ± 0.00318, P 3.1572051 ± 0.0000237 d, 41.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1921 c folded, Kepler](figures/Kepler-1921_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1921 b, Kepler-1921 c subtracted; 84,452 points over 1875.84 d, white noise 3541 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 21.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82409 d | 274700 | 0.51 | 122.9 | 1 | residue (1 transit with data) |
| 78.88938 d | 126600 | 0.51 | 78.63 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -55.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.4σ; odd/even depths differ by 104.9σ (320434 and 3981 ppm): an eclipsing binary at 157.7788 d?) |
| 82.02129 d | 100900 | 0.51 | 70.92 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 77.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 95.3σ; odd/even depths differ by 100.7σ (320432 and 4716 ppm): an eclipsing binary at 164.0426 d?) |
| 66.77192 d | 99740 | 0.51 | 70.09 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 71.2σ; another planet's transit or a gap's edge?)) |
| 94.41635 d | 97180 | 0.714 | 69.47 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -47.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1921 b, Kepler-1921 c subtracted; 65,059 points over 1470.42 d, white noise 132.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.643625 d | 55.31 | 2.84 | 10.61 | 174 | threshold |
| 22.93095 d | 79.27 | 2.6 | 8.49 | 59 | alias |
| 15.28745 d | 61.72 | 2.45 | 7.88 | 88 | alias |
| 53.50585 d | 106.8 | 2.7 | 7.484 | 25 | alias |
| 3.821854 d | 27.99 | 2.65 | 7.4 | 352 | alias (odd/even depths differ by 7.2σ; odd/even depths differ by 7.4σ (1 and 57 ppm): an eclipsing binary at 7.6437 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

