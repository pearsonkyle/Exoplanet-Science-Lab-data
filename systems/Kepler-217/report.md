# Kepler-217

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 240178935 | 9 | 30 min, 10 min, 2 min | 69,572 | 2458683 to 2460533 |
| Kepler | kplr009590976 | 17 | 29 min, 59 s | 119,330 | 2454954 to 2456415 |

## Kepler-217 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 38.2) | — | 0.01164 +0.00024 −0.00023 | 86.03 +0.52 −0.49 | 0.580 +0.047 −0.058 | 8.38 +0.34 −0.33 | 4.080 +0.073 −0.075 | 135 +6 −5 | ok, 234 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 245 transits folded at one period: T0 2455686.55040 ± 0.00339, P 5.3749391 ± 0.0000433 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-217 b folded, Kepler](figures/Kepler-217_b_kepler_fold.svg)

## Kepler-217 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 147 | folded (SNR 19.6) | — | 0.01043 +0.00031 −0.00032 | 85.86 +0.25 −0.23 | 0.823 +0.017 −0.020 | 11.40 +0.47 −0.41 | 3.371 +0.097 −0.080 | 109 +7 −6 | ok, 146 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455683.59765 ± 0.00291, P 8.5860295 ± 0.0000593 d, 89.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-217 c folded, Kepler](figures/Kepler-217_c_kepler_fold.svg)

## Kepler-217 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 321 | folded (SNR 17.9) | — | 0.00716 +0.00025 −0.00025 | 86.30 +1.21 −0.85 | 0.438 +0.086 −0.133 | 6.77 +0.27 −0.23 | 3.988 +0.187 −0.130 | 51 +4 −4 | ok, 318 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 337 transits folded at one period: T0 2455684.57187 ± 0.00302, P 3.8868572 ± 0.0000278 d, 55.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-217 d folded, Kepler](figures/Kepler-217_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-217 b, Kepler-217 c, Kepler-217 d subtracted; 69,172 points over 1849.77 d, white noise 4443 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.71453 d | 398300 | 0.452 | 120.5 | 1 | residue (1 transit with data) |
| 69.19614 d | 395400 | 0.452 | 119.9 | 1 | residue (1 transit with data) |
| 49.17281 d | 225600 | 0.452 | 90.39 | 1 | residue (1 transit with data) |
| 97.17631 d | 221800 | 0.452 | 90.3 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -58.5σ; another planet's transit or a gap's edge?)) |
| 56.23324 d | 221700 | 0.452 | 89.98 | 1 | residue (1 transit with data; odd/even depths differ by 84.5σ (-375 and 399542 ppm): an eclipsing binary at 112.4665 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-217 b, Kepler-217 c, Kepler-217 d subtracted; 118,944 points over 1461.01 d, white noise 119.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.50542 d | 1257 | 2.91 | 63.79 | 9 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 4, 151.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 57.1σ; odd/even depths differ by 55.4σ (10 and 2238 ppm): an eclipsing binary at 197.0108 d?) |
| 99.90448 d | 1142 | 2.92 | 61.65 | 10 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 4, 153.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.2σ; odd/even depths differ by 48.2σ (9 and 1849 ppm): an eclipsing binary at 199.8090 d?) |
| 86.6593 d | 929.2 | 3.03 | 56.18 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 5, 157.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 81.1σ; odd/even depths differ by 81.2σ (2943 and 37 ppm): an eclipsing binary at 173.3186 d?) |
| 91.40835 d | 911.6 | 2.84 | 55.09 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 5, 157.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.8σ; odd/even depths differ by 55.4σ (1852 and 11 ppm): an eclipsing binary at 182.8167 d?) |
| 85.38025 d | 918.9 | 2.78 | 54.81 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 5, 157.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.7σ; odd/even depths differ by 56.2σ (1940 and 48 ppm): an eclipsing binary at 170.7605 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

