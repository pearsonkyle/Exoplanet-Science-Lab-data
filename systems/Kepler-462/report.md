# Kepler-462

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269263577 | 9 | 2 min | 162,883 | 2458683 to 2460559 |
| Kepler | kplr008056665 | 33 | 29 min, 59 s | 1,139,153 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.301 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-462 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 6.08 | 0.01741 +0.00014 −0.00016 | 89.52 +0.09 −0.07 | 0.464 +0.053 −0.073 | 56.85 +2.19 −1.91 | 9.978 +0.046 −0.045 | 303 +5 −6 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**All missions on one line:** 14 times over 3.9 yr; T0 2455407.009735 ± 0.001030, P 84.68817373 ± 2.4e-4 d; χ²ᵣ 1.859, scatter 6.527 min (median error 6.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): -97410 ± 45700 ms/yr (ΔBIC -5.798).

![O − C of Kepler-462 b](figures/Kepler-462_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.540 +0.053 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.01751 +0.00018 −0.00016, i 89.55 +0.07 −0.06°, b 0.464 +0.047 −0.062, a/R★ 58.96 +1.88 −1.75.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 8290 m/s, mass < 265.6 M Jup (95%), e held.

![Kepler-462 b folded, Kepler](figures/Kepler-462_b_kepler_fold.svg)

## Kepler-462 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 5.69) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 5 | 5.03 | 0.02277 +0.00043 −0.00039 | 89.50 +0.02 −0.02 | 0.894 +0.007 −0.007 | 106.04 +3.02 −3.46 | 7.183 +0.074 −0.069 | 519 +20 −18 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 2.8 yr; T0 2455538.048070 ± 0.012500, P 207.58120435 ± 6.8e-3 d; χ²ᵣ 61.24, scatter 30 min (median error 5.03 min). Flags: excess scatter.

![O − C of Kepler-462 c](figures/Kepler-462_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.540 +0.053 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.02296 +0.00034 −0.00034, i 89.52 +0.02 −0.02°, b 0.899 +0.006 −0.007, a/R★ 107.18 +3.42 −3.19.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 4709 m/s, mass < 203.4 M Jup (95%), e held.

![Kepler-462 c folded, Kepler](figures/Kepler-462_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-462 b, Kepler-462 c subtracted; 162,295 points over 1875.85 d, white noise 2503 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.90003 d | 1976 | 6.47 | 11.3 | 3 | residue (single event: one transit carries 53% of the SNR²) |
| 93.59755 d | 2700 | 5.05 | 10 | 2 | unstable (single event: one transit carries 69% of the SNR²) |
| 75.18829 d | 1666 | 6.47 | 9.898 | 3 | unstable (single event: one transit carries 65% of the SNR²) |
| 96.88256 d | 2232 | 3.6 | 9.729 | 2 | unstable (single event: one transit carries 67% of the SNR²) |
| 61.98229 d | 1054 | 7.07 | 9.03 | 4 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 26, -4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-462 b, Kepler-462 c subtracted; 1,135,939 points over 1470.43 d, white noise 297.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.88556 d | 167.2 | 0.58 | 9.133 | 9 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 5.6σ (64 and 271 ppm): an eclipsing binary at 157.7711 d?) |
| 0.9638216 d | 5.23 | 8.73 | 8.723 | 1136 | threshold |
| 56.95142 d | 138.8 | 0.52 | 8.269 | 14 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 59.5; odd/even depths differ by 3.2σ) |
| 39.40929 d | 84.31 | 0.852 | 7.678 | 17 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 37, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (132 and 42 ppm): an eclipsing binary at 78.8186 d?) |
| 65.84728 d | 91.36 | 1.03 | 7.664 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 22, 22.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 5.5σ (11 and 144 ppm): an eclipsing binary at 131.6946 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-462 b, Kepler-462 c subtracted; 1,298,748 points over 5605.67 d, white noise 300.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 100.0033 d | 115.4 | 0.96 | 6.588 | 11 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 3.6σ (43 and 173 ppm): an eclipsing binary at 200.0066 d?) |
| 12.50462 d | 27.06 | 1.42 | 5.918 | 102 | alias |
| 7.209522 d | 17.57 | 1.86 | 5.573 | 178 | alias |
| 10.29078 d | 16.62 | 2.88 | 5.384 | 132 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 142, 21.2σ; another planet's transit or a gap's edge?)) |
| 7.885104 d | 22.08 | 1 | 5.234 | 124 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

