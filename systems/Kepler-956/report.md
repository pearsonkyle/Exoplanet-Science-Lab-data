# Kepler-956

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424867045 | 10 | 30 min, 10 min, 3 min, 2 min | 93,294 | 2458683 to 2460559 |
| Kepler | kplr011298298 | 20 | 29 min, 59 s | 343,793 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.497 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.265 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 4.777 mmag (an upper bound).

## Kepler-956 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 228 | 211 | 5.23 | 0.02567 +0.00025 −0.00027 | 86.43 +0.20 −0.23 | 0.823 +0.017 −0.017 | 13.22 +0.53 −0.53 | 1.860 +0.020 −0.018 | 659 +13 −14 | ok, not converged, 211 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 211 times over 4.0 yr; T0 2455687.584639 ± 0.000368, P 5.24867139 ± 4.6e-6 d; χ²ᵣ 2.342, scatter 8.891 min (median error 5.23 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 232.62 d, half-amplitude 7.973 ± 0.51 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 4.94e-29.

![O − C of Kepler-956 b](figures/Kepler-956_b_oc.svg)

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 4591 m/s, mass < 42.24 M Jup (95%), e held.

![Kepler-956 b folded, Kepler](figures/Kepler-956_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-956 b subtracted; 92,773 points over 1875.84 d, white noise 4557 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.58. Listed: 94.0438 d (26350 ppm, SNR 25.48, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.0438 d | 26350 | 3.15 | 25.48 | 2 | threshold (single event: one transit carries 89% of the SNR²) |
| 68.05019 d | 23490 | 2.63 | 20.95 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, -8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.0σ; odd/even depths differ by 16.3σ (3588 and 29995 ppm): an eclipsing binary at 136.1004 d?; odd/even transits offset by 45.9 min (3.4σ): an eccentric eclipsing binary at 136.1004 d?) |
| 95.18389 d | 16490 | 3.43 | 20.34 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?)) |
| 81.81369 d | 16300 | 3.44 | 20.08 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.2σ; another planet's transit or a gap's edge?)) |
| 66.38332 d | 15260 | 3.15 | 19.56 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 16, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.5σ; odd/even depths differ by 14.8σ (27955 and 4821 ppm): an eclipsing binary at 132.7666 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-956 b subtracted; 342,312 points over 1459.46 d, white noise 121.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.696446 d | 24.16 | 9.36 | 7.874 | 257 | threshold (one transit deviates (epoch 267, 6.7σ; another planet's transit or a gap's edge?)) |
| 89.23447 d | 120.3 | 8.86 | 7.59 | 10 | alias (inconsistent depths: χ²/dof 5.7) |
| 99.70423 d | 117 | 6.8 | 7.352 | 13 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 6.6σ; odd/even depths differ by 5.7σ (38 and 218 ppm): an eclipsing binary at 199.4085 d?) |
| 9.393505 d | 29 | 9.93 | 6.871 | 128 | alias (one transit deviates (epoch 133, 6.8σ; another planet's transit or a gap's edge?)) |
| 7.786492 d | 33.72 | 5.6 | 6.751 | 155 | alias (one transit deviates (epoch 183, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-956 b subtracted; 435,176 points over 5594.69 d, white noise 125.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.79121 d | 117 | 7.28 | 8.835 | 13 | alias (inconsistent depths: χ²/dof 8.8) |
| 41.43529 d | 61.64 | 6.51 | 6.783 | 36 | alias |
| 54.45257 d | 89.78 | 3.85 | 6.648 | 26 | alias |
| 45.12635 d | 79.16 | 3.6 | 6.147 | 32 | candidate |
| 27.22493 d | 53.41 | 4.26 | 5.916 | 53 | candidate (one transit deviates (epoch 52, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (27 and 81 ppm): an eclipsing binary at 54.4499 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

