# Kepler-990

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273591945 | 4 | 2 min | 68,820 | 2460313 to 2460559 |
| Kepler | kplr009967771 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-990 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 34.4) | — | 0.01979 +0.00053 −0.00056 | 88.70 +0.46 −0.38 | 0.491 +0.104 −0.152 | 21.64 +1.59 −1.43 | 3.130 +0.080 −0.077 | 392 +21 −22 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 119 transits folded at one period: T0 2455692.09743 ± 0.00276, P 9.9172787 ± 0.0000649 d, 375 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.621 +0.198 −0.190 g/cm³, every a/R★ from it): Rp/R★ 0.02012 +0.00040 −0.00044, i 88.37 +0.21 −0.21°, b 0.579 +0.048 −0.057, a/R★ 20.35 +0.80 −0.83.

**Velocities:** no useful velocities.

![Kepler-990 b folded, Kepler](figures/Kepler-990_b_kepler_fold.svg)

## Kepler-990 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 179 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 1981 | folded (SNR 41.8) | — | 0.01264 +0.00028 −0.00024 | 86.78 +2.18 −3.35 | 0.159 +0.161 −0.107 | 2.82 +0.07 −0.09 | 1.479 +0.037 −0.032 | 160 +7 −6 | ok, not converged, 1975 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2114 transits folded at one period: T0 2455694.11843 ± 0.00128, P 0.5383540 ± 0.00000164 d, 161 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.621 +0.198 −0.190 g/cm³, every a/R★ from it): Rp/R★ 0.01246 +0.00034 −0.00034, i 86.74 +2.15 −3.14°, b 0.167 +0.151 −0.110, a/R★ 2.92 +0.11 −0.12.

**Velocities:** no useful velocities.

![Kepler-990 c folded, Kepler](figures/Kepler-990_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-990 b, Kepler-990 c subtracted; 68,447 points over 246.341 d, white noise 21190 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.71048 d | 17670 | 2.85 | 7.995 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 17.12549 d | 9537 | 2.93 | 7.465 | 5 | candidate |
| 20.59781 d | 8785 | 3.71 | 6.364 | 5 | candidate (single event: one transit carries 54% of the SNR²) |
| 21.58731 d | 8155 | 3.24 | 5.67 | 4 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 10, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (2848 and 13301 ppm): an eclipsing binary at 43.1746 d?) |
| 3.989304 d | 4989 | 1.11 | 5.434 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-990 b, Kepler-990 c subtracted; 51,582 points over 1459.45 d, white noise 253.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.84087 d | 194.2 | 1.27 | 6.206 | 20 | candidate |
| 95.52432 d | 256 | 2.03 | 5.881 | 11 | alias |
| 1.691267 d | 88.8 | 0.222 | 5.193 | 0 |  (0 transits with data) |
| 36.06953 d | 119.9 | 2.63 | 4.756 | 25 | residue |
| 4.228191 d | 37.03 | 2.48 | 4.563 | 250 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

