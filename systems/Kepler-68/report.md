# Kepler-68

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417676622 | 11 | 2 min | 187,573 | 2458683 to 2460559 |
| Kepler | kplr011295426 | 42 | 29 min, 59 s | 1,580,512 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 0.7889 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-68 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | folded (SNR 18.8) | — | 0.01778 +0.00046 −0.00043 | 87.14 +0.41 −0.35 | 0.528 +0.046 −0.063 | 10.57 +0.36 −0.35 | 3.400 +0.058 −0.048 | 316 +17 −15 | ok, 51 windows |
| Kepler | 228 | 222 | 1.57 | 0.01749 +0.00017 −0.00016 | 87.19 +0.40 −0.32 | 0.513 +0.042 −0.057 | 10.54 +0.37 −0.31 | 3.437 +0.009 −0.008 | 306 +6 −6 | ok, not converged, 45 windows |

TESS: too shallow to time transit by transit; all 59 transits folded at one period: T0 2459622.79034 ± 0.00306, P 5.3987527 ± 0.0000305 d, 276 ppm in the fold.

Kepler fit: 45 of 222 windows fitted (one in 5), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 222 times over 4.0 yr; T0 2455811.272724 ± 0.000073, P 5.39875159 ± 1.1e-6 d; χ²ᵣ 1.099, scatter 2.476 min (median error 1.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): -331.5 ± 182 ms/yr (ΔBIC 1.741).

![O − C of Kepler-68 b](figures/Kepler-68_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.772 +0.077 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.01751 +0.00017 −0.00019, i 87.22 +0.36 −0.30°, b 0.514 +0.040 −0.051, a/R★ 10.60 +0.34 −0.30.

**Transits and velocities in one fit** (261 velocities: HIRES · Weiss 2024, 94; HARPN HARPN · DRS 3.3.12, 167; left out as too coarse for this planet: Gaia RVS): K 3.15 +0.23 −0.24 m/s, mass 0.0283 +0.0022 −0.0022 M Jup (9.0 M⊕), e 0.047 +0.041 −0.031 (consistent with zero: under 0.115 at 95%). The catalogue: K 2.83 m/s, 0.02526521 M Jup, e 0.09. Also fitted as velocity signals: Kepler-68 d (K 17.2 m/s), Kepler-68 e (K 3.9 m/s), Kepler-68 c (K 0.3 m/s).

![Kepler-68 b folded, TESS](figures/Kepler-68_b_tess_fold.svg)

![Kepler-68 b folded, Kepler](figures/Kepler-68_b_kepler_fold.svg)

## Kepler-68 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 26.3) | — | 0.00766 +0.00025 −0.00028 | 87.15 +0.19 −0.18 | 0.775 +0.025 −0.042 | 15.49 +0.51 −0.49 | 3.042 +0.211 −0.104 | 59 +4 −4 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455689.75752 ± 0.00267, P 9.6050492 ± 0.0000605 d, 47.1 ppm in the fold.

Kepler fit: 64 of 127 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.772 +0.077 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.00746 +0.00060 −0.00067, i 87.06 +0.35 −0.20°, b 0.804 +0.036 −0.095, a/R★ 15.56 +0.50 −0.44.

**Transits and velocities in one fit** (312 velocities: HIRES · Weiss 2024, 98; HARPN HARPN · DRS 3.3.12, 214; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 0.7524 m/s, mass < 0.006354 M Jup (95%), e 0.432 +0.241 −0.252 (consistent with zero: under 0.813 at 95%). The catalogue: K 0.37 m/s, 0.00409026 M Jup, e 0.099. Also fitted as velocity signals: Kepler-68 d (K 17.3 m/s), Kepler-68 e (K 4.0 m/s), Kepler-68 b (K 3.2 m/s).

![Kepler-68 c folded, Kepler](figures/Kepler-68_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-68 b, Kepler-68 c subtracted; 186,778 points over 1875.85 d, white noise 838.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.72493 d | 502.6 | 3.74 | 7.945 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 86.14785 d | 435.9 | 2.68 | 6.988 | 3 | alias (single event: one transit carries 64% of the SNR²) |
| 93.56899 d | 374.3 | 5.24 | 6.97 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 72.43518 d | 356.3 | 2.45 | 6.543 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 14.98173 d | 166.1 | 2.76 | 6.449 | 17 | candidate (one transit deviates (epoch 47, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-68 b, Kepler-68 c subtracted; 1,574,062 points over 1470.43 d, white noise 119.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.51. Listed: 58.78546 d (50.48 ppm, SNR 10.57, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.54947 d | 45.78 | 5.84 | 12.08 | 14 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 60.2; odd/even depths differ by 11.7σ; odd/even depths differ by 11.7σ (96 and 7 ppm): an eclipsing binary at 171.0989 d?) |
| 90.12621 d | 33.31 | 7.9 | 11.06 | 14 | residue (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 36.7; odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (19 and 52 ppm): an eclipsing binary at 180.2524 d?) |
| 47.24086 d | 79.19 | 0.915 | 11.06 | 21 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 107.4; odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (116 and 35 ppm): an eclipsing binary at 94.4817 d?) |
| 37.19889 d | 89.43 | 0.591 | 10.95 | 25 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 130.2) |
| 74.45967 d | 33.43 | 7.41 | 10.71 | 15 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, 20.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (19 and 53 ppm): an eclipsing binary at 148.9193 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-68 b, Kepler-68 c subtracted; 1,761,618 points over 5605.67 d, white noise 120.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.08. Listed: 92.0128 d (42.21 ppm, SNR 12.74, 16 transits); 74.46202 d (36.82 ppm, SNR 12.29, 21 transits); 48.57077 d (26.37 ppm, SNR 11.64, 31 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.0128 d | 42.21 | 6.74 | 12.74 | 16 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 6, 25.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.3σ (17 and 80 ppm): an eclipsing binary at 184.0256 d?) |
| 74.46202 d | 36.82 | 7.41 | 12.29 | 21 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 8, 25.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (18 and 60 ppm): an eclipsing binary at 148.9240 d?) |
| 94.59425 d | 40.43 | 6.27 | 11.97 | 16 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 6, 25.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.0σ (20 and 67 ppm): an eclipsing binary at 189.1885 d?) |
| 48.57077 d | 26.37 | 7.03 | 11.64 | 31 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 29.1; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (17 and 35 ppm): an eclipsing binary at 97.1415 d?) |
| 80.96145 d | 34.62 | 6.46 | 11.35 | 20 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 40.7; odd/even depths differ by 10.5σ; odd/even depths differ by 9.6σ (67 and 8 ppm): an eclipsing binary at 161.9229 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

