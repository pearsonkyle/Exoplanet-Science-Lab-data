# Kepler-109

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122441003 | 9 | 30 min, 2 min | 147,241 | 2458683 to 2460559 |
| Kepler | kplr005094751 | 43 | 29 min, 59 s | 1,646,714 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.924 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.541 mmag (an upper bound).

## Kepler-109 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | part by part | — | 0.02692 +0.00117 −0.00133 | 87.04 +0.44 −0.40 | 0.590 +0.053 −0.067 | 11.44 +0.54 −0.49 | 3.696 +0.093 −0.082 | 724 +64 −70 | ok, 36 windows |
| Kepler | 203 | 198 | 6.06 | 0.01673 +0.00021 −0.00025 | 87.08 +0.39 −0.38 | 0.574 +0.047 −0.057 | 11.27 +0.48 −0.46 | 3.693 +0.038 −0.030 | 280 +7 −8 | ok, 50 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458694.97488 ± null, P 6.5817781 ± 0.000142 d, 305 ppm in the fold.

Kepler fit: 50 of 198 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 198 times over 4.0 yr; T0 2455707.847129 ± 0.000323, P 6.48163659 ± 5.9e-6 d; χ²ᵣ 1.52, scatter 8.797 min (median error 6.06 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 323 ± 989 ms/yr (ΔBIC 5.126).

![O − C of Kepler-109 b](figures/Kepler-109_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.650 +0.039 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.01658 +0.00039 −0.00037, i 87.34 +0.28 −0.34°, b 0.526 +0.052 −0.048, a/R★ 11.30 +0.22 −0.39.

**Transits and velocities in one fit** (86 velocities: HIRES · Weiss 2024, 36; HARPN HARPN · DRS 3.3.12, 50; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.037 m/s, mass < 0.03553 M Jup (95%), e 0.328 +0.191 −0.195 (consistent with zero: under 0.626 at 95%). The catalogue: K 1.6 m/s, 0.01541712 M Jup, e 0.11. Also fitted as velocity signals: Kepler-109 c (K 1.0 m/s).

![Kepler-109 b folded, TESS](figures/Kepler-109_b_tess_fold.svg)

![Kepler-109 b folded, Kepler](figures/Kepler-109_b_kepler_fold.svg)

## Kepler-109 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.54) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 62 | 4.82 | 0.01764 +0.00016 −0.00016 | 89.56 +0.30 −0.32 | 0.191 +0.127 −0.130 | 24.92 +0.42 −0.85 | 6.502 +0.025 −0.022 | 311 +6 −6 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.54; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 54 windows (the model integrates over the longer exposure).

Kepler fit: 31 of 62 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 62 times over 4.0 yr; T0 2455692.143668 ± 0.000489, P 21.22259893 ± 2.8e-5 d; χ²ᵣ 1.624, scatter 7.122 min (median error 4.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13730 ± 5070 ms/yr (ΔBIC -7.794).

![O − C of Kepler-109 c](figures/Kepler-109_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.650 +0.039 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.01740 +0.00029 −0.00028, i 89.55 +0.30 −0.34°, b 0.195 +0.135 −0.131, a/R★ 24.92 +0.49 −0.86.

**Transits and velocities in one fit** (89 velocities: HIRES · Weiss 2024, 38; HARPN HARPN · DRS 3.3.12, 51; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 2.252 m/s, mass < 0.03038 M Jup (95%), e 0.149 +0.244 −0.110 (consistent with zero: under 0.561 at 95%). The catalogue: K 1.8 m/s, 0.02580009 M Jup, e 0.098. Also fitted as velocity signals: Kepler-109 b (K 1.2 m/s).

![Kepler-109 c folded, Kepler](figures/Kepler-109_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-109 b, Kepler-109 c subtracted; 146,623 points over 1874.76 d, white noise 3164 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.66961 d | 1589 | 2.08 | 5.956 | 3 | candidate |
| 41.89505 d | 1077 | 2.26 | 5.811 | 6 | candidate |
| 62.90703 d | 903.5 | 9.45 | 5.693 | 4 | candidate |
| 2.737387 d | 588.1 | 0.439 | 5 | 69 | candidate |
| 5.229367 d | 464.2 | 1.26 | 4.816 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-109 b, Kepler-109 c subtracted; 1,641,750 points over 1470.42 d, white noise 367.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Listed: 95.18656 d (67.8 ppm, SNR 10.68, 13 transits); 73.38654 d (69.1 ppm, SNR 9.431, 17 transits); 72.55129 d (50.01 ppm, SNR 9.268, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.18656 d | 67.8 | 7.44 | 10.68 | 13 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 43.7; odd/even depths differ by 9.9σ; odd/even depths differ by 9.8σ (12 and 138 ppm): an eclipsing binary at 190.3731 d?) |
| 71.39206 d | 43.64 | 10.1 | 9.439 | 18 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (93 and 15 ppm): an eclipsing binary at 142.7841 d?) |
| 73.38654 d | 69.1 | 5.12 | 9.431 | 17 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 8, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (35 and 98 ppm): an eclipsing binary at 146.7731 d?) |
| 72.55129 d | 50.01 | 8.02 | 9.268 | 17 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 29.3) |
| 67.2251 d | 52.07 | 6.63 | 8.967 | 19 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 9, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.0σ (99 and 27 ppm): an eclipsing binary at 134.4502 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-109 b, Kepler-109 c subtracted; 1,716,750 points over 5605.67 d, white noise 370.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Listed: 95.18621 d (68.6 ppm, SNR 11.04, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.18621 d | 68.6 | 7.44 | 11.04 | 17 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 34.5; odd/even depths differ by 10.0σ; odd/even depths differ by 10.0σ (13 and 138 ppm): an eclipsing binary at 190.3724 d?) |
| 72.55215 d | 58.52 | 6.8 | 10.03 | 20 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 28.0) |
| 71.39232 d | 45.14 | 10.1 | 9.672 | 19 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 31.1; odd/even depths differ by 8.7σ; odd/even depths differ by 8.3σ (93 and 14 ppm): an eclipsing binary at 142.7846 d?) |
| 78.45664 d | 50.1 | 8.23 | 9.45 | 18 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 24.6; odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (28 and 69 ppm): an eclipsing binary at 156.9133 d?) |
| 47.59277 d | 40.44 | 7.57 | 9.128 | 31 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 20.0; odd/even depths differ by 6.4σ; odd/even depths differ by 6.3σ (68 and 12 ppm): an eclipsing binary at 95.1855 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

