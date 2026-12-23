# Kepler-101

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48304653 | 12 | 30 min, 10 min, 3 min, 2 min | 90,575 | 2458683 to 2460559 |
| Kepler | kplr010905239 | 22 | 29 min, 59 s | 473,242 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 5.222 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-101 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | folded (SNR 7.71) | — | 0.02847 +0.00299 −0.00283 | 84.32 +1.53 −1.30 | 0.621 +0.119 −0.163 | 6.25 +0.27 −0.27 | 3.523 +0.404 −0.410 | 810 +179 −153 | ok, 84 windows |
| Kepler | 344 | 343 | 3.68 | 0.03418 +0.00035 −0.00034 | 84.81 +0.53 −0.55 | 0.600 +0.039 −0.042 | 6.23 +0.22 −0.23 | 3.873 +0.019 −0.017 | 1168 +24 −23 | ok, not converged, 172 windows |

TESS: too shallow to time transit by transit; all 97 transits folded at one period: T0 2459621.63500 ± 0.0055, P 3.4877121 ± 0.0000354 d, 827 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 84 windows (the model integrates over the longer exposure).

Kepler fit: 172 of 343 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 343 times over 4.0 yr; T0 2455638.691210 ± 0.000135, P 3.48768756 ± 1.2e-6 d; χ²ᵣ 1.147, scatter 3.967 min (median error 3.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): -194.9 ± 206 ms/yr (ΔBIC 4.812).

![O − C of Kepler-101 b](figures/Kepler-101_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.376 +0.047 −0.045 g/cm³, every a/R★ from it): Rp/R★ 0.03369 +0.00038 −0.00035, i 85.22 +0.73 −0.73°, b 0.519 +0.055 −0.063, a/R★ 6.23 +0.25 −0.26.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 4150 m/s, mass < 35.62 M Jup (95%), e held. The catalogue: K 19.4 m/s, 0.16 M Jup, e 0.086.

![Kepler-101 b folded, TESS](figures/Kepler-101_b_tess_fold.svg)

![Kepler-101 b folded, Kepler](figures/Kepler-101_b_kepler_fold.svg)

## Kepler-101 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 198 | folded (SNR 11.3) | — | 0.00690 +0.00065 −0.00063 | 86.01 +1.21 −0.79 | 0.626 +0.113 −0.182 | 9.02 +0.41 −0.40 | 4.056 +0.497 −0.501 | 48 +9 −8 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455695.08408 ± 0.00383, P 6.0297412 ± 0.0000548 d, 51.5 ppm in the fold.

Kepler fit: 99 of 197 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.376 +0.047 −0.045 g/cm³, every a/R★ from it): Rp/R★ 0.00670 +0.00184 −0.00172, i 85.09 +2.95 −0.94°, b 0.768 +0.137 −0.453, a/R★ 8.98 +0.36 −0.37.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 4797 m/s, mass < 48.62 M Jup (95%), e held. The catalogue: K 1.17 m/s, 0.01 M Jup, e 0.

![Kepler-101 c folded, Kepler](figures/Kepler-101_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-101 b, Kepler-101 c subtracted; 90,081 points over 1875.84 d, white noise 4371 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.9. Listed: 86.72057 d (16150 ppm, SNR 22.03, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.72057 d | 16150 | 4.49 | 22.03 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 18.3σ; another planet's transit or a gap's edge?)) |
| 79.59732 d | 11850 | 4.84 | 19.07 | 3 | threshold (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 316.6; odd/even depths differ by 14.3σ; odd/even depths differ by 13.3σ (379 and 18117 ppm): an eclipsing binary at 159.1946 d?) |
| 58.44943 d | 9163 | 3.51 | 15.99 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 28, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.1σ (1792 and 12108 ppm): an eclipsing binary at 116.8989 d?) |
| 67.08355 d | 7212 | 4.14 | 15.68 | 4 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 24, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.4σ (2383 and 12900 ppm): an eclipsing binary at 134.1671 d?) |
| 63.36888 d | 9141 | 3.51 | 15.48 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 25, 24.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 7.2σ (11367 and 351 ppm): an eclipsing binary at 126.7378 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-101 b, Kepler-101 c subtracted; 472,081 points over 1459.45 d, white noise 174.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Listed: 0.7050674 d (16.68 ppm, SNR 8.932, 1696 transits); 30.14885 d (58.8 ppm, SNR 7.278, 39 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.487733 d | 41.74 | 6.42 | 15.25 | 344 | residue (inconsistent depths: χ²/dof 2.2) |
| 1.743903 d | 24.85 | 6.42 | 12.79 | 689 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 8.8σ; odd/even depths differ by 8.7σ (8 and 42 ppm): an eclipsing binary at 3.4878 d?) |
| 1.162615 d | 19.3 | 7.01 | 12.73 | 1035 | residue (inconsistent depths: χ²/dof 1.5) |
| 6.975536 d | 43.5 | 6.85 | 11.58 | 171 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.498, 86% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 0.5812717 d | 9.176 | 11.2 | 10.84 | 2093 | alias (inconsistent depths: χ²/dof 1.2; odd/even depths differ by 6.1σ; odd/even depths differ by 5.8σ (14 and 5 ppm): an eclipsing binary at 1.1625 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-101 b, Kepler-101 c subtracted; 562,322 points over 5594.69 d, white noise 184.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.85435 d | 78.03 | 6.76 | 8.612 | 36 | candidate (inconsistent depths: χ²/dof 3.1; odd/even depths differ by 3.0σ) |
| 55.80488 d | 88.4 | 6.31 | 8.442 | 30 | alias (inconsistent depths: χ²/dof 2.6) |
| 83.70807 d | 104.9 | 6.94 | 8.288 | 18 | alias |
| 69.76639 d | 83.11 | 7.09 | 7.324 | 23 | alias (one transit deviates (epoch 11, 2.8σ; another planet's transit or a gap's edge?)) |
| 60.63776 d | 99.28 | 3.52 | 6.23 | 24 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 88, 21.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

