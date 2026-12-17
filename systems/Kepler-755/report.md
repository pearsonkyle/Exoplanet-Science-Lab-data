# Kepler-755

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239227652 | 8 | 30 min, 10 min, 2 min | 83,494 | 2458683 to 2460559 |
| Kepler | kplr005809890 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Kepler-755 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 161 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 1008 | folded (SNR 64.7) | — | 0.01663 +0.00046 −0.00046 | 85.96 +1.04 −0.75 | 0.424 +0.065 −0.099 | 6.03 +0.21 −0.20 | 1.492 +0.032 −0.023 | 277 +16 −15 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1075 transits folded at one period: T0 2455694.80195 ± 0.0013, P 1.2690892 ± 0.00000391 d, 284 ppm in the fold.

Kepler fit: 111 of 222 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-755 b folded, Kepler](figures/Kepler-755_b_kepler_fold.svg)

## Kepler-755 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 4.65) | — | — | — | — | — | — | — | not run |
| Kepler | 446 | folded (SNR 35.3) | — | 0.01592 +0.00059 −0.00056 | 85.66 +0.25 −0.22 | 0.779 +0.022 −0.025 | 10.31 +0.33 −0.29 | 1.384 +0.042 −0.041 | 253 +19 −17 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 480 transits folded at one period: T0 2455694.34543 ± 0.00118, P 2.8531363 ± 0.00000797 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-755 c folded, Kepler](figures/Kepler-755_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-755 b, Kepler-755 c subtracted; 83,113 points over 1875.84 d, white noise 8089 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.81208 d | 134900 | 4.75 | 42.45 | 1 | residue (1 transit with data) |
| 82.37537 d | 150500 | 2.77 | 33.59 | 1 |  (1 transit with data) |
| 89.88546 d | 42050 | 4.7 | 25.5 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.8σ; another planet's transit or a gap's edge?)) |
| 98.83642 d | 40550 | 4.7 | 24.62 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 30.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.4σ; odd/even depths differ by 35.6σ (5660 and 137081 ppm): an eclipsing binary at 197.6728 d?) |
| 94.15839 d | 32220 | 4.7 | 21.97 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-755 b, Kepler-755 c subtracted; 455,821 points over 1459.45 d, white noise 192 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.92885 d | 67.72 | 8.07 | 6.556 | 25 | alias (one transit deviates (epoch 14, 4.6σ; another planet's transit or a gap's edge?)) |
| 31.84465 d | 86.28 | 3.72 | 6.317 | 42 | alias (one transit deviates (epoch 25, 3.8σ; another planet's transit or a gap's edge?)) |
| 9.745386 d | 32.99 | 5.77 | 5.779 | 132 | alias |
| 2.763124 d | 28.86 | 2.11 | 5.484 | 465 | alias (one transit deviates (epoch 299, 4.4σ; another planet's transit or a gap's edge?)) |
| 0.6463769 d | 29.82 | 0.387 | 5.051 | 432 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

