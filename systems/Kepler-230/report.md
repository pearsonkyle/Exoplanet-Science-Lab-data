# Kepler-230

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377782363 | 4 | 2 min | 63,293 | 2460313 to 2460559 |
| Kepler | kplr011018648 | 16 | 29 min, 59 s | 211,932 | 2454965 to 2456424 |

## Kepler-230 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.86) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 30 | 6.49 | 0.03827 +0.00058 −0.00057 | 89.72 +0.17 −0.14 | 0.253 +0.109 −0.154 | 51.44 +1.28 −1.89 | 4.881 +0.052 −0.047 | 1465 +45 −43 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.86; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.8 yr; T0 2455810.195072 ± 0.005380, P 32.62940009 ± 4.2e-4 d; χ²ᵣ 49.41, scatter 44.09 min (median error 6.49 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1191.5 d, half-amplitude 56.14 ± 1.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.97e-12 (near the sampling: an alias is possible).

![O − C of Kepler-230 b](figures/Kepler-230_b_oc.svg)

**Velocities:** no velocities.

![Kepler-230 b folded, Kepler](figures/Kepler-230_b_kepler_fold.svg)

## Kepler-230 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | folded (SNR 12.1) | — | 0.02148 +0.00113 −0.00112 | 89.66 +0.06 −0.05 | 0.607 +0.062 −0.099 | 101.84 +4.38 −4.20 | 5.638 +0.412 −0.244 | 461 +50 −47 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455669.23608 ± 0.00476, P 91.7713994 ± 0.00104 d, 430 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-230 c folded, Kepler](figures/Kepler-230_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-230 b, Kepler-230 c subtracted; 62,932 points over 246.346 d, white noise 24030 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.1264 d | 47020 | 0.62 | 11.26 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, -5.1σ; another planet's transit or a gap's edge?)) |
| 19.09782 d | 36270 | 0.573 | 11.1 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 12, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.3σ (17273 and 42679 ppm): an eclipsing binary at 38.1956 d?) |
| 26.22382 d | 49980 | 0.54 | 11.09 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -5.4σ; another planet's transit or a gap's edge?)) |
| 25.18253 d | 47830 | 0.579 | 11.05 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (74278 and 11777 ppm): an eclipsing binary at 50.3651 d?) |
| 16.75628 d | 49930 | 0.512 | 10.99 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (78284 and 13522 ppm): an eclipsing binary at 33.5126 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-230 b, Kepler-230 c subtracted; 211,295 points over 1459.46 d, white noise 357.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.52215 d | 260.4 | 0.483 | 6.367 | 13 | alias (one transit deviates (epoch 138, 8.2σ; another planet's transit or a gap's edge?)) |
| 1.79044 d | 109.7 | 0.408 | 5.879 | 66 | candidate |
| 6.598845 d | 174.1 | 0.575 | 5.751 | 18 | alias |
| 9.6754 d | 161.3 | 0.932 | 5.594 | 12 | alias |
| 4.745308 d | 124.5 | 0.735 | 5.55 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
