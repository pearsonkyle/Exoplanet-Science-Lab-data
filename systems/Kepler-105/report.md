# Kepler-105

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625964 | 12 | 30 min, 2 min | 155,232 | 2458683 to 2460559 |
| Kepler | kplr009579641 | 39 | 29 min, 59 s | 1,387,829 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 3.879 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 4.803 mmag (an upper bound).

## Kepler-105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 6.19) | — | — | — | — | — | — | — | not run |
| Kepler | 215 | 214 | 3.26 | 0.02316 +0.00021 −0.00022 | 87.47 +0.29 −0.25 | 0.556 +0.037 −0.046 | 12.42 +0.41 −0.37 | 2.906 +0.013 −0.014 | 536 +10 −10 | ok, not converged, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 171 windows (the model integrates over the longer exposure).

Kepler fit: 107 of 214 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 214 times over 4.0 yr; T0 2455680.554008 ± 0.000178, P 5.41220891 ± 2.3e-6 d; χ²ᵣ 1.415, scatter 4.804 min (median error 3.26 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 525.8 ± 423 ms/yr (ΔBIC 3.185).

![O − C of Kepler-105 b](figures/Kepler-105_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.305 +0.153 −0.143 g/cm³, every a/R★ from it): Rp/R★ 0.02299 +0.00031 −0.00032, i 87.68 +0.36 −0.34°, b 0.511 +0.052 −0.063, a/R★ 12.64 +0.48 −0.48.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2128 m/s, mass < 18.67 M Jup (95%), e held.

![Kepler-105 b folded, Kepler](figures/Kepler-105_b_kepler_fold.svg)

## Kepler-105 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 43.7) | — | 0.01351 +0.00027 −0.00027 | 87.55 +0.25 −0.23 | 0.643 +0.037 −0.045 | 15.06 +0.60 −0.53 | 2.836 +0.052 −0.061 | 182 +7 −7 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455691.72525 ± 0.0026, P 7.1259400 ± 0.0000437 d, 155 ppm in the fold.

Kepler fit: 56 of 166 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.305 +0.153 −0.143 g/cm³, every a/R★ from it): Rp/R★ 0.01408 +0.00054 −0.00054, i 87.69 +0.28 −0.28°, b 0.613 +0.049 −0.063, a/R★ 15.19 +0.57 −0.57.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2846 m/s, mass < 27.39 M Jup (95%), e held.

![Kepler-105 c folded, Kepler](figures/Kepler-105_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-105 b, Kepler-105 c subtracted; 154,509 points over 1875.84 d, white noise 4302 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.13764 d | 3491 | 3.13 | 8.151 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 90.80965 d | 3946 | 2.42 | 8.057 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 60.53977 d | 3946 | 2.42 | 8.057 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 97.10774 d | 2929 | 3.14 | 7.972 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 88.96297 d | 2814 | 6.67 | 7.701 | 3 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-105 b, Kepler-105 c subtracted; 1,383,285 points over 1470.43 d, white noise 484 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.98092 d | 1354 | 1.79 | 68.53 | 9 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 173.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 77.2σ; odd/even depths differ by 78.3σ (22 and 3082 ppm): an eclipsing binary at 183.9618 d?) |
| 99.63657 d | 1226 | 1.84 | 66.29 | 10 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 175.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 79.0σ; odd/even depths differ by 78.8σ (3019 and 45 ppm): an eclipsing binary at 199.2731 d?) |
| 94.77712 d | 1122 | 1.81 | 63.22 | 11 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 177.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 53.3σ; odd/even depths differ by 53.2σ (1937 and 26 ppm): an eclipsing binary at 189.5542 d?) |
| 87.38563 d | 1091 | 1.92 | 62.82 | 11 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 176.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.8σ; odd/even depths differ by 66.6σ (23 and 2325 ppm): an eclipsing binary at 174.7713 d?) |
| 82.78465 d | 1021 | 1.88 | 61.08 | 12 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 178.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.4σ; odd/even depths differ by 59.5σ (2024 and 30 ppm): an eclipsing binary at 165.5693 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-105 b, Kepler-105 c subtracted; 1,537,789 points over 5605.67 d, white noise 497.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.2. Listed: 91.98556 d (1273 ppm, SNR 69.06, 11 transits); 68.96068 d (862.4 ppm, SNR 57.09, 18 transits); 60.28547 d (786.2 ppm, SNR 54.17, 22 transits); 71.6228 d (754.3 ppm, SNR 53.37, 20 transits); 63.40611 d (737.4 ppm, SNR 51.8, 21 transits); 58.90559 d (700.3 ppm, SNR 51.38, 23 transits); 45.2986 d (559.7 ppm, SNR 45.74, 28 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.98556 d | 1273 | 1.95 | 69.06 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 175.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 76.4σ; odd/even depths differ by 76.8σ (40 and 2898 ppm): an eclipsing binary at 183.9711 d?) |
| 99.64087 d | 1058 | 2 | 60.13 | 12 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 155.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 69.9σ; odd/even depths differ by 69.9σ (2574 and 58 ppm): an eclipsing binary at 199.2817 d?) |
| 68.96068 d | 862.4 | 1.92 | 57.09 | 18 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 184.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.2σ; odd/even depths differ by 54.7σ (53 and 1711 ppm): an eclipsing binary at 137.9214 d?) |
| 60.28547 d | 786.2 | 1.83 | 54.17 | 22 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 185.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.7σ; odd/even depths differ by 44.8σ (1341 and 23 ppm): an eclipsing binary at 120.5709 d?) |
| 61.32274 d | 784.9 | 1.84 | 53.5 | 20 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 185.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 52.5σ; odd/even depths differ by 52.9σ (1555 and 18 ppm): an eclipsing binary at 122.6455 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

