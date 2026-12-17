# Kepler-393

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159580535 | 8 | 30 min, 10 min, 2 min | 77,384 | 2458711 to 2460533 |
| Kepler | kplr008883329 | 24 | 29 min, 59 s | 571,699 | 2454965 to 2456415 |

## Kepler-393 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 136 | folded (SNR 15.7) | — | 0.00842 +0.00037 −0.00033 | 88.53 +1.01 −1.21 | 0.377 +0.217 −0.252 | 14.62 +0.97 −1.93 | 4.506 +0.127 −0.188 | 71 +6 −6 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 149 transits folded at one period: T0 2455692.45759 ± 0.00377, P 9.1825436 ± 0.0000827 d, 68.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-393 b folded, Kepler](figures/Kepler-393_b_kepler_fold.svg)

## Kepler-393 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 12.3) | — | 0.00802 +0.00035 −0.00035 | 88.89 +0.76 −0.91 | 0.371 +0.218 −0.247 | 19.07 +1.35 −2.36 | 5.473 +0.144 −0.149 | 64 +6 −6 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455689.47414 ± 0.00482, P 14.6135342 ± 0.000168 d, 58 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-393 c folded, Kepler](figures/Kepler-393_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-393 b, Kepler-393 c subtracted; 76,933 points over 1821.75 d, white noise 7131 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Listed: 86.48658 d (13820 ppm, SNR 15.19, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.48658 d | 13820 | 2.47 | 15.19 | 2 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 5.0σ; another planet's transit or a gap's edge?)) |
| 57.65772 d | 13820 | 2.47 | 15.19 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 30, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (7668 and 20351 ppm): an eclipsing binary at 115.3154 d?) |
| 71.95552 d | 12490 | 3.17 | 14.61 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 9, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (6064 and 18136 ppm): an eclipsing binary at 143.9110 d?) |
| 89.9444 d | 12470 | 3.17 | 14.58 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, -5.2σ; another planet's transit or a gap's edge?)) |
| 99.4852 d | 12220 | 3.17 | 14.03 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (18135 and 5045 ppm): an eclipsing binary at 198.9704 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-393 b, Kepler-393 c subtracted; 569,834 points over 1450.04 d, white noise 127.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.75812 d | 78.34 | 5.4 | 7.042 | 16 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 17, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.2σ (121 and 27 ppm): an eclipsing binary at 155.5162 d?) |
| 96.96221 d | 95.07 | 3.45 | 6.442 | 14 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 14, 8.3σ; another planet's transit or a gap's edge?)) |
| 6.862544 d | 44.64 | 1.11 | 6.289 | 83 | alias |
| 2.596929 d | 21.89 | 1.37 | 5.539 | 401 | candidate |
| 0.7985835 d | 17.7 | 0.596 | 5.368 | 453 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

