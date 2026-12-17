# Kepler-431

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123231081 | 8 | 30 min, 2 min | 119,443 | 2458683 to 2460533 |
| Kepler | kplr007582689 | 24 | 29 min, 59 s | 453,667 | 2454954 to 2456424 |

## Kepler-431 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 10.6) | — | 0.00468 +0.00032 −0.00030 | 88.64 +0.94 −1.18 | 0.225 +0.195 −0.154 | 9.43 +0.36 −0.30 | 5.357 +0.234 −0.371 | 22 +3 −3 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455692.11822 ± 0.00465, P 6.8025378 ± 0.0000745 d, 22 ppm in the fold.

Kepler fit: 92 of 183 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-431 b folded, Kepler](figures/Kepler-431_b_kepler_fold.svg)

## Kepler-431 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 3.63) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 8.99) | — | 0.00490 +0.00027 −0.00029 | 86.98 +0.46 −0.44 | 0.595 +0.071 −0.079 | 11.29 +0.43 −0.42 | 4.795 +0.231 −0.276 | 24 +3 −3 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 160 transits folded at one period: T0 2455686.81128 ± 0.00557, P 8.7031215 ± 0.000114 d, 21 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-431 c folded, Kepler](figures/Kepler-431_c_kepler_fold.svg)

## Kepler-431 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 1.48) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | folded (SNR 11.4) | — | 0.00608 +0.00028 −0.00030 | 87.22 +0.30 −0.28 | 0.676 +0.044 −0.056 | 13.90 +0.51 −0.48 | 4.880 +0.258 −0.216 | 37 +3 −4 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455685.77202 ± 0.00449, P 11.9214733 ± 0.000156 d, 31.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-431 d folded, Kepler](figures/Kepler-431_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-431 b, Kepler-431 c, Kepler-431 d subtracted; 118,915 points over 1849.75 d, white noise 2291 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.54372 d | 1709 | 5.12 | 9.222 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 56.74711 d | 1497 | 2.87 | 8.645 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 58.57878 d | 1077 | 3.7 | 8.103 | 4 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?)) |
| 90.79633 d | 1254 | 3.41 | 7.889 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |
| 72.63707 d | 1254 | 3.41 | 7.889 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-431 b, Kepler-431 c, Kepler-431 d subtracted; 451,960 points over 1470.43 d, white noise 80.09 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.62934 d | 20.36 | 7.45 | 6.002 | 42 | alias |
| 3.918501 d | 20.17 | 0.98 | 5.672 | 74 | alias (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 3.4σ) |
| 2.297272 d | 12.14 | 1.51 | 5.552 | 540 | alias |
| 4.85949 d | 19.22 | 1.29 | 5.535 | 182 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 302, 15.3σ; another planet's transit or a gap's edge?)) |
| 1.595648 d | 12.42 | 1.03 | 5.53 | 232 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

