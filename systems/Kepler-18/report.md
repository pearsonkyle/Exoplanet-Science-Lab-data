# Kepler-18

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273690178 | 9 | 2 min, 10 min | 118,036 | 2458683 to 2460559 |
| Kepler | kplr008644288 | 46 | 29 min, 59 s | 1,787,497 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 7.493 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 2.207 mmag (an upper bound).

## Kepler-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 367 | folded (SNR 56) | — | 0.01549 +0.00038 −0.00038 | 86.75 +0.39 −0.42 | 0.596 +0.049 −0.054 | 10.47 +0.42 −0.40 | 2.104 +0.053 −0.047 | 240 +12 −12 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 393 transits folded at one period: T0 2455688.48109 ± 0.0018, P 3.5047227 ± 0.0000149 d, 247 ppm in the fold.

Kepler fit: 92 of 367 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.764 +0.084 −0.137 g/cm³, every a/R★ from it): Rp/R★ 0.01623 +0.00091 −0.00093, i 87.11 +0.66 −0.51°, b 0.523 +0.095 −0.116, a/R★ 10.46 +0.17 −0.28.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3382 m/s, mass < 25.44 M Jup (95%), e held. The catalogue: K 5.2 m/s, 0.022 M Jup, e 0.

![Kepler-18 b folded, Kepler](figures/Kepler-18_b_kepler_fold.svg)

## Kepler-18 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | folded (SNR 11.6) | — | 0.04440 +0.00194 −0.00210 | 89.48 +0.36 −0.47 | 0.157 +0.138 −0.108 | 17.15 +0.48 −0.47 | 3.493 +0.097 −0.109 | 1971 +176 −182 | ok, 30 windows |
| Kepler | 170 | 169 | 1.48 | 0.04300 +0.00038 −0.00036 | 89.02 +0.44 −0.31 | 0.295 +0.082 −0.126 | 17.16 +0.53 −0.49 | 3.404 +0.009 −0.009 | 1849 +32 −31 | ok, not converged, 169 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459622.12304 ± 0.00314, P 7.6415899 ± 0.0000443 d, 1980 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 164 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 169 times over 4.0 yr; T0 2455724.923734 ± 0.000225, P 7.64155775 ± 4.4e-6 d; χ²ᵣ 8.024, scatter 4.178 min (median error 1.48 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 266.74 d, half-amplitude 5.595 ± 0.163 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.06e-67.

![O − C of Kepler-18 c](figures/Kepler-18_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.764 +0.084 −0.137 g/cm³, every a/R★ from it): Rp/R★ 0.04273 +0.00040 −0.00027, i 89.38 +0.41 −0.39°, b 0.190 +0.110 −0.126, a/R★ 17.59 +0.28 −0.47.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 2822 m/s, mass < 27.11 M Jup (95%), e held. The catalogue: K 5.1 m/s, 0.054 M Jup, e 0.

![Kepler-18 c folded, TESS](figures/Kepler-18_c_tess_fold.svg)

![Kepler-18 c folded, Kepler](figures/Kepler-18_c_kepler_fold.svg)

## Kepler-18 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 13.5) | — | 0.06032 +0.00227 −0.00239 | 89.48 +0.32 −0.37 | 0.249 +0.169 −0.152 | 27.23 +0.94 −0.84 | 4.260 +0.141 −0.162 | 3638 +279 −283 | ok, 15 windows |
| Kepler | 88 | 88 | 1.05 | 0.05474 +0.00028 −0.00031 | 88.60 +0.05 −0.06 | 0.643 +0.015 −0.015 | 26.40 +0.40 −0.45 | 3.599 +0.010 −0.009 | 2997 +31 −34 | ok, 88 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459626.86043 ± 0.00319, P 14.8588049 ± 0.0000876 d, 3470 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 85 windows (the model integrates over the longer exposure).

**All missions on one line:** 88 times over 3.9 yr; T0 2455733.817343 ± 0.000237, P 14.85893366 ± 9.1e-6 d; χ²ᵣ 8.754, scatter 3.171 min (median error 1.05 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 265.55 d, half-amplitude 4.288 ± 0.166 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.47e-36.

![O − C of Kepler-18 d](figures/Kepler-18_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.764 +0.084 −0.137 g/cm³, every a/R★ from it): Rp/R★ 0.05404 +0.00044 −0.00033, i 88.74 +0.06 −0.10°, b 0.601 +0.029 −0.018, a/R★ 27.41 +0.43 −0.73.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 2599 m/s, mass < 32.02 M Jup (95%), e held. The catalogue: K 7.3 m/s, 0.052 M Jup, e 0.

![Kepler-18 d folded, TESS](figures/Kepler-18_d_tess_fold.svg)

![Kepler-18 d folded, Kepler](figures/Kepler-18_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-18 b, Kepler-18 c, Kepler-18 d subtracted; 117,556 points over 1875.85 d, white noise 7260 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.03313 d | 19840 | 1.07 | 9.06 | 1 |  (1 transit with data) |
| 73.64903 d | 4658 | 4.56 | 8.405 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 98.70253 d | 6084 | 3.54 | 8.154 | 2 | candidate (single event: one transit carries 88% of the SNR²) |
| 68.49127 d | 7758 | 1.41 | 7.996 | 3 | candidate (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 51.6) |
| 84.62187 d | 3936 | 4.56 | 7.81 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.4σ (2429 and 7254 ppm): an eclipsing binary at 169.2437 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-18 b, Kepler-18 c, Kepler-18 d subtracted; 1,782,485 points over 1470.43 d, white noise 774.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.86376 d | 46.42 | 4.99 | 8.508 | 87 | residue (inconsistent depths: χ²/dof 3.0) |
| 84.87108 d | 154.4 | 2.42 | 8.14 | 16 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 13.2σ; another planet's transit or a gap's edge?)) |
| 81.78845 d | 131.1 | 2.6 | 7.205 | 16 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 13.7σ; another planet's transit or a gap's edge?)) |
| 80.67015 d | 128.2 | 2.59 | 7.138 | 17 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 13.1σ; another planet's transit or a gap's edge?)) |
| 57.30973 d | 86.51 | 3.61 | 6.72 | 22 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 3.9σ; odd/even depths differ by 3.5σ (47 and 137 ppm): an eclipsing binary at 114.6195 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-18 b, Kepler-18 c, Kepler-18 d subtracted; 1,900,956 points over 5605.67 d, white noise 792.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.23356 d | 119.6 | 2.04 | 6.652 | 25 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 16, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 61.62178 d | 106.1 | 2.37 | 6.162 | 22 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.1σ (184 and 9 ppm): an eclipsing binary at 123.2436 d?) |
| 68.39625 d | 93.81 | 2.27 | 5.564 | 25 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (156 and 39 ppm): an eclipsing binary at 136.7925 d?) |
| 54.8458 d | 81.06 | 2.28 | 5.216 | 28 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 19, 14.8σ; another planet's transit or a gap's edge?)) |
| 34.34692 d | 65.48 | 2.12 | 4.962 | 44 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 10.3; odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (6 and 120 ppm): an eclipsing binary at 68.6938 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
