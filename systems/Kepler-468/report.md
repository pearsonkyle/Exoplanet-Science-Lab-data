# Kepler-468

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299087490 | 11 | 30 min, 2 min | 165,242 | 2458711 to 2460559 |
| Kepler | kplr011449844 | 25 | 29 min, 59 s | 714,676 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.568 d in 3 of 10 sectors; 5-95 % range 11.43 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.954 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 1.835 mmag (an upper bound). Rotation period: **9.568 d** (TESS).

## Kepler-468 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 2.81 | 0.14519 +0.00198 −0.00218 | 89.62 +0.10 −0.08 | 0.401 +0.069 −0.091 | 60.31 +2.08 −1.90 | 5.224 +0.071 −0.063 | 21081 +579 −628 | ok, 6 windows |
| Kepler | 30 | 30 | 0.511 | 0.13950 +0.00055 −0.00047 | 89.85 +0.04 −0.04 | 0.174 +0.042 −0.043 | 65.63 +0.39 −0.48 | 5.045 +0.009 −0.009 | 19460 +153 −130 | ok, 30 windows |

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 36 times over 15.2 yr; T0 2455562.034249 ± 0.000109, P 38.47878049 ± 8.3e-6 d; χ²ᵣ 4.36, scatter 1.447 min (median error 0.634 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -99.4 ± 251 ms/yr (ΔBIC 2.898).

![O − C of Kepler-468 b](figures/Kepler-468_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 30 transits, TESS 6 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.13928 +0.00044 −0.00037, i 89.87 +0.04 −0.04°, P 38.478780858 d (+3.4e-6 −3.8e-6), converged. Each mission alone: Kepler 0.139498 ± 0.000508, TESS 0.145191 ± 0.00208 (2.66σ apart).

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 27210 m/s, mass < 593 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held.

**Long baseline:** 36 times over 15.17 yr (Kepler 30, TESS 6): dP/dt -99.4 ± 254 ms/yr (ΔBIC 3.43). No flag.

![All published times of Kepler-468 b](figures/Kepler-468_b_baseline.svg)

![Kepler-468 b folded, TESS](figures/Kepler-468_b_tess_fold.svg)

![Kepler-468 b folded, Kepler](figures/Kepler-468_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-468 b subtracted; 164,419 points over 1847.82 d, white noise 7193 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.74204 d | 2599 | 9.45 | 6.92 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 90.07902 d | 4230 | 3.76 | 6.655 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 72.07085 d | 3648 | 2.09 | 6.527 | 4 | candidate |
| 52.92564 d | 2491 | 3.47 | 6.413 | 5 | unstable |
| 27.54096 d | 3074 | 1.55 | 6.284 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-468 b subtracted; 712,739 points over 1459.45 d, white noise 203.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.98964 d | 555.2 | 1.41 | 12.43 | 11 | residue (inconsistent depths: χ²/dof 13.3; odd/even depths differ by 3.6σ (412 and 737 ppm): an eclipsing binary at 153.9793 d?) |
| 5.541958 d | 44.53 | 19.7 | 12.07 | 204 | threshold (inconsistent depths: χ²/dof 2.1) |
| 90.765 d | 284.6 | 6.15 | 10.42 | 12 | threshold (inconsistent depths: χ²/dof 18.8) |
| 11.08575 d | 53.98 | 17.7 | 9.868 | 104 | threshold (one transit deviates (epoch 12, 10.4σ; another planet's transit or a gap's edge?)) |
| 73.06261 d | 330.3 | 2.55 | 9.533 | 14 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 20.7; odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (515 and 130 ppm): an eclipsing binary at 146.1252 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-468 b subtracted; 877,399 points over 5594.69 d, white noise 819 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.99692 d | 196.9 | 11.6 | 12.63 | 18 | residue (inconsistent depths: χ²/dof 31.9; odd/even depths differ by 8.1σ; odd/even depths differ by 8.1σ (95 and 348 ppm): an eclipsing binary at 153.9938 d?) |
| 90.76595 d | 286.2 | 6.15 | 12.32 | 16 | threshold (inconsistent depths: χ²/dof 19.1) |
| 84.69794 d | 278.4 | 5.09 | 11.25 | 18 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 10.7; odd/even depths differ by 5.0σ; odd/even depths differ by 4.1σ (184 and 397 ppm): an eclipsing binary at 169.3959 d?) |
| 68.4373 d | 206 | 5.61 | 10.73 | 23 | threshold (inconsistent depths: χ²/dof 16.2) |
| 64.25339 d | 226.2 | 5.05 | 10.6 | 21 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 18.4; odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (314 and 163 ppm): an eclipsing binary at 128.5068 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

