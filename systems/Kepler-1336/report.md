# Kepler-1336

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272278272 | 4 | 2 min | 69,250 | 2460313 to 2460559 |
| Kepler | kplr009962455 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1336 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 17.7) | — | 0.01196 +0.00039 −0.00035 | 89.28 +0.48 −0.50 | 0.235 +0.151 −0.157 | 18.44 +0.62 −0.67 | 9.380 +0.271 −0.281 | 143 +9 −8 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455694.78067 ± 0.00802, P 23.1979681 ± 0.000442 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.222 +0.021 −0.021 g/cm³, every a/R★ from it): Rp/R★ 0.01197 +0.00037 −0.00036, i 89.27 +0.46 −0.44°, b 0.232 +0.137 −0.146, a/R★ 18.49 +0.57 −0.61.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 18260 m/s, mass < 290.6 M Jup (95%), e held.

![Kepler-1336 b folded, Kepler](figures/Kepler-1336_b_kepler_fold.svg)

## Kepler-1336 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 15.4) | — | 0.01282 +0.00077 −0.00066 | 82.75 +0.37 −0.36 | 0.922 +0.010 −0.013 | 7.31 +0.32 −0.30 | 2.554 +0.130 −0.105 | 164 +20 −16 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 201 transits folded at one period: T0 2455692.31675 ± 0.00216, P 5.7772308 ± 0.0000296 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.222 +0.021 −0.021 g/cm³, every a/R★ from it): Rp/R★ 0.01292 +0.00069 −0.00062, i 82.76 +0.28 −0.30°, b 0.922 +0.009 −0.009, a/R★ 7.32 +0.23 −0.24.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 18690 m/s, mass < 177.4 M Jup (95%), e held.

![Kepler-1336 c folded, Kepler](figures/Kepler-1336_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1336 b, Kepler-1336 c subtracted; 68,881 points over 246.344 d, white noise 11850 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.353632 d | 1992 | 0.948 | 5.407 | 43 | candidate |
| 5.34646 d | 2173 | 1.96 | 5.233 | 18 | unstable |
| 3.435926 d | 2736 | 0.753 | 5.074 | 25 | candidate |
| 2.673257 d | 1489 | 1.82 | 5.047 | 37 | alias |
| 3.108923 d | 1567 | 1.92 | 4.943 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1336 b, Kepler-1336 c subtracted; 51,540 points over 1459.45 d, white noise 192.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.427684 d | 42.02 | 1.67 | 4.996 | 194 | unstable |
| 6.934377 d | 56.93 | 1.15 | 4.877 | 48 | candidate |
| 100.0044 d | 93.39 | 5.02 | 4.739 | 12 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 12, 4.7σ; another planet's transit or a gap's edge?)) |
| 1.160219 d | 38.35 | 0.38 | 4.721 | 0 |  (0 transits with data) |
| 4.832089 d | 32.23 | 1.9 | 4.336 | 221 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

