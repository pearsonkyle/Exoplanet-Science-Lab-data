# Kepler-403

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159174926 | 9 | 30 min, 2 min | 136,108 | 2458711 to 2460559 |
| Kepler | kplr009886361 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-403 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 192 | folded (SNR 24.5) | — | 0.00783 +0.00017 −0.00018 | 88.85 +0.84 −0.92 | 0.182 +0.135 −0.131 | 9.04 +0.22 −0.27 | 5.871 +0.106 −0.111 | 61 +3 −3 | ok, 189 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 207 transits folded at one period: T0 2455691.69099 ± 0.00533, P 7.0314510 ± 0.000089 d, 58.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-403 b folded, Kepler](figures/Kepler-403_b_kepler_fold.svg)

## Kepler-403 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 16.5) | — | 0.01281 +0.00054 −0.00055 | 88.54 +0.07 −0.07 | 0.899 +0.010 −0.012 | 35.37 +1.47 −1.29 | 5.436 +0.205 −0.141 | 164 +14 −14 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455679.37230 ± 0.00466, P 54.2812752 ± 0.000601 d, 116 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-403 c folded, Kepler](figures/Kepler-403_c_kepler_fold.svg)

## Kepler-403 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 21.4) | — | 0.00816 +0.00021 −0.00021 | 89.35 +0.45 −0.56 | 0.158 +0.131 −0.109 | 13.88 +0.39 −0.41 | 7.376 +0.248 −0.138 | 67 +3 −3 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455698.58139 ± 0.00668, P 13.6116260 ± 0.000216 d, 60.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-403 d folded, Kepler](figures/Kepler-403_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-403 b, Kepler-403 c, Kepler-403 d subtracted; 131,461 points over 1847.82 d, white noise 6704 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.62299 d | 4844 | 10.2 | 13.16 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 95.28981 d | 3545 | 21.6 | 13.02 | 5 | residue (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 12.2; odd/even depths differ by 5.3σ) |
| 68.06485 d | 2934 | 19.9 | 12.7 | 5 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 14.9) |
| 51.94014 d | 5204 | 18.2 | 12.59 | 2 | unstable (single event: one transit carries 78% of the SNR²) |
| 85.00463 d | 5005 | 15.4 | 12.56 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-403 b, Kepler-403 c, Kepler-403 d subtracted; 64,580 points over 1459.45 d, white noise 99.45 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.23526 d | 183.4 | 1.79 | 10.83 | 13 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.5σ (271 and 79 ppm): an eclipsing binary at 196.4705 d?) |
| 81.59479 d | 163.1 | 1.88 | 10.72 | 16 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 13, 24.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.6σ (263 and 61 ppm): an eclipsing binary at 163.1896 d?) |
| 24.56057 d | 37.68 | 8.27 | 10.68 | 59 | threshold |
| 99.39661 d | 135.3 | 3.42 | 10.63 | 12 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 10, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.1σ (43 and 225 ppm): an eclipsing binary at 198.7932 d?) |
| 93.37666 d | 133.5 | 2.96 | 10.28 | 14 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (209 and 59 ppm): an eclipsing binary at 186.7533 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

