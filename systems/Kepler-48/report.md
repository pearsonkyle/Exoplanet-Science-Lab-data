# Kepler-48

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171882123 | 8 | 30 min, 10 min, 2 min | 86,346 | 2458683 to 2460559 |
| Kepler | kplr005735762 | 43 | 29 min, 59 s | 1,663,197 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 5.662 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.651 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-48 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | 226 | 6.83 | 0.02027 +0.00031 −0.00029 | 89.03 +0.63 −0.59 | 0.224 +0.123 −0.143 | 13.16 +0.29 −0.48 | 2.762 +0.022 −0.022 | 411 +13 −12 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler fit: 57 of 226 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 226 times over 4.0 yr; T0 2455745.432250 ± 0.000363, P 4.77801002 ± 4.4e-6 d; χ²ᵣ 1.49, scatter 9.058 min (median error 6.83 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 405.19 d, half-amplitude 4.653 ± 0.574 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.22e-8.

![O − C of Kepler-48 b](figures/Kepler-48_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.804 +0.104 −0.111 g/cm³, every a/R★ from it): Rp/R★ 0.01957 +0.00063 −0.00057, i 89.14 +0.56 −0.66°, b 0.195 +0.148 −0.127, a/R★ 12.96 +0.24 −0.27.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 2644 m/s, mass < 19.95 M Jup (95%), e held. The catalogue: K 1.62 m/s, 0.01239656 M Jup, e 0.

![Kepler-48 b folded, Kepler](figures/Kepler-48_b_kepler_fold.svg)

## Kepler-48 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 5.56) | — | — | — | — | — | — | — | not run |
| Kepler | 124 | 124 | 2.87 | 0.02845 +0.00036 −0.00037 | 88.80 +0.29 −0.23 | 0.437 +0.065 −0.093 | 20.87 +0.87 −0.81 | 3.302 +0.021 −0.020 | 809 +21 −21 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.56; 7.1 and above the same search at other phases are needed).

Kepler fit: 42 of 124 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 124 times over 4.0 yr; T0 2455761.277783 ± 0.000188, P 9.67393566 ± 4.9e-6 d; χ²ᵣ 1.268, scatter 3.311 min (median error 2.87 min). Flags: periodic candidate.

Strongest period in the O − C: 388.4 d, half-amplitude 2.511 ± 0.35 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.27e-8.

![O − C of Kepler-48 c](figures/Kepler-48_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.804 +0.104 −0.111 g/cm³, every a/R★ from it): Rp/R★ 0.02796 +0.00049 −0.00047, i 88.88 +0.15 −0.15°, b 0.405 +0.048 −0.044, a/R★ 20.74 +0.39 −0.44.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 2439 m/s, mass < 24.38 M Jup (95%), e held. The catalogue: K 4.74 m/s, 0.04596797 M Jup, e 0.

![Kepler-48 c folded, Kepler](figures/Kepler-48_c_kepler_fold.svg)

## Kepler-48 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 29 | 6.62 | 0.02182 +0.00034 −0.00040 | 89.66 +0.16 −0.13 | 0.336 +0.105 −0.154 | 56.98 +2.26 −2.49 | 5.540 +0.064 −0.049 | 476 +15 −17 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

**All missions on one line:** 29 times over 3.9 yr; T0 2455751.195250 ± 0.000912, P 42.89629073 ± 1.1e-4 d; χ²ᵣ 1.341, scatter 8.934 min (median error 6.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1476 ± 17200 ms/yr (ΔBIC 3.357).

![O − C of Kepler-48 d](figures/Kepler-48_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.804 +0.104 −0.111 g/cm³, every a/R★ from it): Rp/R★ 0.02119 +0.00040 −0.00040, i 89.85 +0.10 −0.11°, b 0.143 +0.108 −0.098, a/R★ 55.99 +1.05 −1.17.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 3059 m/s, mass < 51.21 M Jup (95%), e held. The catalogue: K 1.57 m/s, 0.025 M Jup, e 0.

![Kepler-48 d folded, Kepler](figures/Kepler-48_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-48 b, Kepler-48 c, Kepler-48 d subtracted; 85,963 points over 1875.84 d, white noise 3890 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 45.9. Listed: 55.9922 d (183600 ppm, SNR 132.1, 2 transits); 27.28808 d (57630 ppm, SNR 52.59, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.61249 d | 729300 | 0.402 | 180.5 | 0 | threshold (0 transits with data) |
| 89.21232 d | 717500 | 0.376 | 180.4 | 0 | threshold (0 transits with data) |
| 72.20366 d | 726800 | 0.336 | 180.3 | 0 | threshold (0 transits with data) |
| 71.26907 d | 838700 | 0.43 | 180.1 | 0 | threshold (0 transits with data) |
| 76.3225 d | 939400 | 0.402 | 180.1 | 0 | threshold (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-48 b, Kepler-48 c, Kepler-48 d subtracted; 1,658,562 points over 1470.43 d, white noise 642.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.10388 d | 368.8 | 0.872 | 10.92 | 11 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 15, 20.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.5σ (702 and 121 ppm): an eclipsing binary at 192.2078 d?) |
| 95.14003 d | 533.2 | 0.426 | 10.65 | 11 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 23.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.4σ (778 and 109 ppm): an eclipsing binary at 190.2801 d?) |
| 73.76193 d | 388 | 0.551 | 10.62 | 16 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 19, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (719 and 136 ppm): an eclipsing binary at 147.5239 d?) |
| 68.68553 d | 344.5 | 0.592 | 10.33 | 17 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 40.1; odd/even depths differ by 8.1σ; odd/even depths differ by 8.1σ (661 and 121 ppm): an eclipsing binary at 137.3711 d?) |
| 37.05202 d | 166.4 | 0.907 | 8.153 | 30 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 39, 22.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-48 b, Kepler-48 c, Kepler-48 d subtracted; 1,745,459 points over 5605.67 d, white noise 649.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 44.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.64531 d | 330.4 | 0.343 | 9.038 | 27 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 29, 27.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 6.4σ (597 and 132 ppm): an eclipsing binary at 99.2906 d?) |
| 49.12267 d | 187.4 | 0.919 | 8.374 | 28 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 29, 23.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (368 and 35 ppm): an eclipsing binary at 98.2453 d?) |
| 65.20765 d | 208.3 | 0.931 | 8.116 | 21 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 22, 22.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 4.9σ (79 and 333 ppm): an eclipsing binary at 130.4153 d?) |
| 58.61911 d | 199.4 | 0.898 | 7.895 | 21 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 25, 23.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 4.9σ (324 and 74 ppm): an eclipsing binary at 117.2382 d?) |
| 41.48393 d | 149 | 0.66 | 6.212 | 32 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 35, 22.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.1σ (245 and 48 ppm): an eclipsing binary at 82.9679 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

