# Kepler-170

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120253745 | 7 | 2 min | 122,050 | 2459391 to 2460533 |
| Kepler | kplr006266741 | 25 | 29 min, 59 s | 842,724 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 11.2 ppt. ZTF r: 7.342 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-170 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | 100 | 7.67 | 0.02635 +0.00030 −0.00029 | 89.35 +0.42 −0.43 | 0.194 +0.121 −0.123 | 17.12 +0.28 −0.53 | 3.568 +0.026 −0.025 | 694 +16 −15 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 68 windows (the model integrates over the longer exposure).

**All missions on one line:** 100 times over 3.9 yr; T0 2455843.158251 ± 0.000630, P 7.93056765 ± 1.2e-5 d; χ²ᵣ 1.696, scatter 10.07 min (median error 7.67 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 353.5 ± 2080 ms/yr (ΔBIC 4.556).

![O − C of Kepler-170 b](figures/Kepler-170_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.482 +0.080 −0.121 g/cm³, every a/R★ from it): Rp/R★ 0.02619 +0.00048 −0.00050, i 89.48 +0.36 −0.44°, b 0.156 +0.123 −0.105, a/R★ 17.02 +0.30 −0.48.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 23200 m/s, mass < 276.5 M Jup (95%), e held.

![Kepler-170 b folded, Kepler](figures/Kepler-170_b_kepler_fold.svg)

## Kepler-170 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | 46 | 8.98 | 0.02593 +0.00038 −0.00044 | 89.05 +0.18 −0.15 | 0.470 +0.056 −0.074 | 28.27 +1.10 −1.00 | 4.107 +0.046 −0.043 | 672 +20 −23 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 3.8 yr; T0 2455796.499188 ± 0.000973, P 16.66592424 ± 3.8e-5 d; χ²ᵣ 1.537, scatter 14.75 min (median error 8.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8578 ± 6350 ms/yr (ΔBIC 1.019).

![O − C of Kepler-170 c](figures/Kepler-170_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.482 +0.080 −0.121 g/cm³, every a/R★ from it): Rp/R★ 0.02538 +0.00050 −0.00055, i 89.06 +0.10 −0.13°, b 0.459 +0.051 −0.045, a/R★ 27.92 +0.49 −0.78.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 41020 m/s, mass < 765.8 M Jup (95%), e held.

![Kepler-170 c folded, Kepler](figures/Kepler-170_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-170 b, Kepler-170 c subtracted; 121,496 points over 1142.48 d, white noise 12520 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.34664 d | 10990 | 1.19 | 7.087 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 68.92168 d | 4526 | 4.92 | 7.058 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 76.02519 d | 4524 | 4.53 | 6.556 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 64.70839 d | 5144 | 4.94 | 6.536 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 24.52379 d | 3515 | 2.44 | 5.935 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-170 b, Kepler-170 c subtracted; 840,468 points over 1426.42 d, white noise 1162 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.35457 d | 301.4 | 2.09 | 9.404 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (414 and 124 ppm): an eclipsing binary at 110.7091 d?) |
| 72.78364 d | 368.8 | 2.11 | 9.039 | 9 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (101 and 598 ppm): an eclipsing binary at 145.5673 d?) |
| 99.56984 d | 308 | 3.63 | 8.759 | 7 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 6, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 5.6σ (108 and 506 ppm): an eclipsing binary at 199.1397 d?) |
| 34.40863 d | 261.3 | 1.49 | 8.478 | 22 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 18, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 73.50649 d | 284 | 2.1 | 7.488 | 11 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (105 and 559 ppm): an eclipsing binary at 147.0130 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-170 b, Kepler-170 c subtracted; 962,283 points over 5568.62 d, white noise 1186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.57902 d | 302.9 | 3.93 | 9.025 | 8 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 6, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (120 and 470 ppm): an eclipsing binary at 199.1580 d?) |
| 82.602 d | 324.2 | 2.18 | 8.609 | 11 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (507 and 146 ppm): an eclipsing binary at 165.2040 d?) |
| 49.68671 d | 244 | 1.99 | 7.703 | 20 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 12, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.8σ (114 and 422 ppm): an eclipsing binary at 99.3734 d?) |
| 73.20181 d | 262.6 | 2.47 | 7.605 | 13 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, 18.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.2σ (-26 and 539 ppm): an eclipsing binary at 146.4036 d?) |
| 64.06103 d | 238.4 | 2.38 | 7.561 | 17 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (391 and 54 ppm): an eclipsing binary at 128.1221 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

