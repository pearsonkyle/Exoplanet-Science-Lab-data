# Kepler-212

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158551888 | 10 | 30 min, 10 min, 2 min | 86,406 | 2458683 to 2460533 |
| Kepler | kplr007515212 | 18 | 29 min, 59 s | 235,613 | 2454965 to 2456424 |

## Kepler-212 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 7.85) | — | 0.00613 +0.00036 −0.00035 | 89.43 +0.40 −0.44 | 0.195 +0.145 −0.138 | 19.29 +0.67 −0.61 | 6.305 +0.252 −0.304 | 38 +5 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455688.00193 ± 0.00897, P 16.2582853 ± 0.000346 d, 31.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-212 b folded, Kepler](figures/Kepler-212_b_kepler_fold.svg)

## Kepler-212 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 46) | — | 0.01541 +0.00020 −0.00020 | 89.71 +0.19 −0.25 | 0.153 +0.124 −0.102 | 30.59 +0.36 −0.79 | 7.969 +0.039 −0.040 | 237 +6 −6 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455691.15309 ± 0.00704, P 31.8048027 ± 0.000531 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-212 c folded, Kepler](figures/Kepler-212_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-212 b, Kepler-212 c subtracted; 85,717 points over 1849.77 d, white noise 8654 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.63289 d | 419600 | 0.432 | 39.67 | 0 |  (0 transits with data) |
| 98.11444 d | 187200 | 0.432 | 26.48 | 1 |  (1 transit with data) |
| 70.00544 d | 161500 | 0.432 | 24.85 | 0 |  (0 transits with data) |
| 83.54331 d | 8849 | 7.02 | 13.04 | 4 | alias (inconsistent depths: χ²/dof 19.1; odd/even depths differ by 3.9σ; odd/even depths differ by 3.2σ (9797 and 2840 ppm): an eclipsing binary at 167.0866 d?) |
| 55.70588 d | 6263 | 9.74 | 12.81 | 6 | alias (inconsistent depths: χ²/dof 12.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.6σ (5247 and 8972 ppm): an eclipsing binary at 111.4118 d?; odd/even transits offset by 103.4 min (4.2σ): an eccentric eclipsing binary at 111.4118 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-212 b, Kepler-212 c subtracted; 234,681 points over 1459.46 d, white noise 108 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.83841 d | 116 | 1.68 | 6.328 | 16 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 20, 12.0σ; another planet's transit or a gap's edge?)) |
| 62.10781 d | 62.64 | 3.31 | 5.196 | 20 | alias |
| 85.33893 d | 80.88 | 2.28 | 4.878 | 13 | candidate |
| 60.13671 d | 42.38 | 5.92 | 4.852 | 17 | candidate |
| 26.55645 d | 55.96 | 1.42 | 4.764 | 39 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 54, 11.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

