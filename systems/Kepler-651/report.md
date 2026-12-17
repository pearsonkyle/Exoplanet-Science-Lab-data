# Kepler-651

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158415898 | 11 | 30 min, 10 min, 2 min | 85,195 | 2458683 to 2460559 |
| Kepler | kplr009578686 | 17 | 29 min, 59 s | 91,075 | 2454965 to 2456424 |

## Kepler-651 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 58 | 9.12 | 0.02342 +0.00041 −0.00042 | 89.47 +0.21 −0.16 | 0.353 +0.089 −0.131 | 38.20 +1.46 −1.47 | 4.106 +0.052 −0.055 | 548 +20 −19 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 58 times over 3.9 yr; T0 2455696.107368 ± 0.001540, P 21.38521414 ± 7.8e-5 d; χ²ᵣ 3.728, scatter 16.61 min (median error 9.12 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1037.9 d, half-amplitude 18.14 ± 1.66 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.37e-8.

![O − C of Kepler-651 b](figures/Kepler-651_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-651 b folded, Kepler](figures/Kepler-651_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-651 b subtracted; 84,738 points over 1875.84 d, white noise 7064 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.55316 d | 138300 | 0.518 | 23.96 | 0 | threshold (0 transits with data) |
| 98.50433 d | 70490 | 0.308 | 16.2 | 0 |  (0 transits with data) |
| 95.48096 d | 26990 | 0.547 | 12.05 | 2 | alias (odd/even depths differ by 7.7σ (45280 and 10678 ppm): an eclipsing binary at 190.9619 d?) |
| 92.81343 d | 10020 | 4.5 | 11.85 | 2 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (7599 and 16682 ppm): an eclipsing binary at 185.6269 d?) |
| 74.52984 d | 11230 | 3.22 | 10.79 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 14, -3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-651 b subtracted; 90,770 points over 1459.45 d, white noise 177 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.93809 d | 190 | 1.86 | 6.883 | 12 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 1, 5.3σ; another planet's transit or a gap's edge?)) |
| 83.01779 d | 153.4 | 2.18 | 6.635 | 16 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 1, 5.5σ; another planet's transit or a gap's edge?)) |
| 7.447577 d | 82.74 | 0.619 | 6.113 | 2 | alias |
| 52.55998 d | 121.8 | 1.95 | 6.065 | 24 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, 6.2σ; another planet's transit or a gap's edge?)) |
| 16.8391 d | 83.8 | 1.23 | 5.864 | 39 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

