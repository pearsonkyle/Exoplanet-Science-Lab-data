# Kepler-338

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258203303 | 9 | 30 min, 2 min | 142,077 | 2458683 to 2460533 |
| Kepler | kplr005511081 | 23 | 29 min, 59 s | 635,377 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.695 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-338 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | 60 | 18 | 0.01293 +0.00025 −0.00023 | 89.40 +0.42 −0.46 | 0.151 +0.110 −0.105 | 14.27 +0.27 −0.33 | 7.333 +0.124 −0.108 | 167 +7 −6 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler fit: 30 of 60 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 60 times over 3.9 yr; T0 2455603.191375 ± 0.001630, P 13.72719138 ± 5.3e-5 d; χ²ᵣ 1.135, scatter 25.61 min (median error 18 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8197 ± 9150 ms/yr (ΔBIC 3.183).

![O − C of Kepler-338 b](figures/Kepler-338_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.316 +0.028 −0.025 g/cm³, every a/R★ from it): Rp/R★ 0.01333 +0.00042 −0.00045, i 89.35 +0.43 −0.53°, b 0.167 +0.132 −0.111, a/R★ 14.66 +0.43 −0.40.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 2685 m/s, mass < 34.34 M Jup (95%), e held.

![Kepler-338 b folded, Kepler](figures/Kepler-338_b_kepler_fold.svg)

## Kepler-338 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 35 | 21.8 | 0.01273 +0.00021 −0.00021 | 89.52 +0.32 −0.36 | 0.180 +0.127 −0.117 | 21.27 +0.36 −0.66 | 8.685 +0.089 −0.078 | 162 +5 −5 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**All missions on one line:** 35 times over 3.9 yr; T0 2455845.239113 ± 0.002060, P 24.31126750 ± 1.3e-4 d; χ²ᵣ 1.408, scatter 32.24 min (median error 21.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 31010 ± 23800 ms/yr (ΔBIC 1.161).

![O − C of Kepler-338 c](figures/Kepler-338_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.316 +0.028 −0.025 g/cm³, every a/R★ from it): Rp/R★ 0.01304 +0.00036 −0.00037, i 89.19 +0.40 −0.29°, b 0.303 +0.100 −0.147, a/R★ 21.46 +0.62 −0.59.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2980 m/s, mass < 46.57 M Jup (95%), e held.

![Kepler-338 c folded, Kepler](figures/Kepler-338_c_kepler_fold.svg)

## Kepler-338 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 19 | 10.6 | 0.01508 +0.00022 −0.00022 | 89.38 +0.28 −0.18 | 0.343 +0.084 −0.150 | 31.93 +1.28 −1.15 | 10.159 +0.086 −0.086 | 227 +7 −7 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**All missions on one line:** 19 times over 3.8 yr; T0 2455909.582865 ± 0.002070, P 44.43019349 ± 2.3e-4 d; χ²ᵣ 2.096, scatter 21.94 min (median error 10.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6280 ± 38200 ms/yr (ΔBIC 2.888).

![O − C of Kepler-338 d](figures/Kepler-338_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.316 +0.028 −0.025 g/cm³, every a/R★ from it): Rp/R★ 0.01473 +0.00027 −0.00027, i 89.42 +0.21 −0.15°, b 0.325 +0.074 −0.114, a/R★ 32.08 +0.93 −0.88.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1304 m/s, mass < 24.48 M Jup (95%), e held.

![Kepler-338 d folded, Kepler](figures/Kepler-338_d_kepler_fold.svg)

## Kepler-338 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.79) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 19.9) | — | 0.00758 +0.00030 −0.00029 | 88.51 +0.88 −0.70 | 0.293 +0.124 −0.169 | 11.25 +0.37 −0.38 | 6.093 +0.204 −0.186 | 57 +5 −4 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455675.33324 ± 0.0055, P 9.3414565 ± 0.000124 d, 59.6 ppm in the fold.

Kepler fit: 53 of 106 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.316 +0.028 −0.025 g/cm³, every a/R★ from it): Rp/R★ 0.00788 +0.00098 −0.00102, i 87.92 +1.27 −1.31°, b 0.412 +0.258 −0.253, a/R★ 11.34 +0.33 −0.31.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 1332 m/s, mass < 14.67 M Jup (95%), e held.

![Kepler-338 e folded, Kepler](figures/Kepler-338_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-338 b, Kepler-338 c, Kepler-338 d, Kepler-338 e subtracted; 141,513 points over 1849.77 d, white noise 2963 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.09258 d | 1814 | 3.24 | 7.378 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 96.11263 d | 1499 | 3.24 | 7.042 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 62.05598 d | 1081 | 3.24 | 6.713 | 5 | alias (single event: one transit carries 58% of the SNR²) |
| 84.9637 d | 1791 | 3.24 | 6.707 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 48.06161 d | 974.1 | 3.17 | 6.559 | 6 | unstable (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-338 b, Kepler-338 c, Kepler-338 d, Kepler-338 e subtracted; 633,407 points over 1437.39 d, white noise 96.94 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77229 d | 196 | 2.47 | 11.87 | 9 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 102.6; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (114 and 249 ppm): an eclipsing binary at 199.5446 d?) |
| 84.53895 d | 141 | 2.62 | 10.96 | 13 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 12, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (81 and 193 ppm): an eclipsing binary at 169.0779 d?) |
| 53.285 d | 132.4 | 2.25 | 10.96 | 18 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 52.7; odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (228 and 38 ppm): an eclipsing binary at 106.5700 d?) |
| 96.54796 d | 168.1 | 2.45 | 10.59 | 10 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 10, 21.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 8.5σ (73 and 340 ppm): an eclipsing binary at 193.0959 d?) |
| 76.24622 d | 157.1 | 2.26 | 10.46 | 12 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 13, 28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.3σ (251 and 60 ppm): an eclipsing binary at 152.4924 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-338 b, Kepler-338 c, Kepler-338 d, Kepler-338 e subtracted; 775,115 points over 5579.6 d, white noise 402.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.80035 d | 192.3 | 2.47 | 12.31 | 11 | alias (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 73.7; odd/even depths differ by 3.2σ; odd/even transits offset by -36.2 min (3.4σ): an eccentric eclipsing binary at 199.6007 d?) |
| 88.83562 d | 182.4 | 2.23 | 11.63 | 11 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 25.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 8.7σ (335 and 57 ppm): an eclipsing binary at 177.6712 d?) |
| 53.28672 d | 136.5 | 2.01 | 11.19 | 21 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 47.2; odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (230 and 45 ppm): an eclipsing binary at 106.5734 d?) |
| 76.24581 d | 155 | 2.33 | 10.88 | 15 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 13, 29.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (248 and 56 ppm): an eclipsing binary at 152.4916 d?) |
| 65.75219 d | 123.8 | 2.41 | 10.23 | 20 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 29.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (48 and 179 ppm): an eclipsing binary at 131.5044 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

