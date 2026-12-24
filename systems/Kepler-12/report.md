# Kepler-12

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405717754 | 13 | 30 min, 2 min, 3 min | 160,887 | 2458683 to 2460559 |
| Kepler | kplr011804465 | 30 | 29 min, 59 s | 1,094,496 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 5.827 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 72 | 69 | 3.08 | 0.11764 +0.00085 −0.00075 | 89.12 +0.63 −0.74 | 0.124 +0.102 −0.088 | 8.06 +0.07 −0.14 | 4.683 +0.028 −0.024 | 13840 +200 −176 | ok, 69 windows |
| Kepler | 233 | 231 | 0.248 | 0.11786 +0.00009 −0.00011 | 88.50 +0.07 −0.07 | 0.208 +0.009 −0.010 | 7.96 +0.01 −0.01 | 4.697 +0.002 −0.002 | 13892 +22 −26 | ok, 231 windows |

Kepler fit: Short cadence binned to 300 s in 165 windows (the model integrates over the longer exposure).

**All missions on one line:** 300 times over 15.3 yr; T0 2455612.010057 ± 0.000013, P 4.43796290 ± 1.4e-7 d; χ²ᵣ 1.3, scatter 9.674 min (median error 0.267 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -0.3534 ± 4.77 ms/yr (ΔBIC 5.697).

![O − C of Kepler-12 b](figures/Kepler-12_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 116 transits, TESS 35 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.11790 +0.00013 −0.00013, i 88.49 +0.10 −0.10°, P 4.4379628878 d (+1.5e-7 −1.7e-7), converged. Each mission alone: Kepler 0.117862 ± 0.000102, TESS 0.117644 ± 0.000798 (0.27σ apart).

**Transits and velocities in one fit** (16 velocities: HIRES · Fortney 2011, 16; left out as too coarse for this planet: Gaia RVS): K 48.17 +4.83 −4.80 m/s, mass 0.4295 +0.0532 −0.0449 M Jup (136.5 M⊕), e 0.030 +0.035 −0.022 (consistent with zero: under 0.103 at 95%). The catalogue: K 48.2 m/s, 0.432 M Jup, e 0.

**Long baseline:** 300 times over 15.33 yr (Kepler 231, TESS 69): dP/dt -0.3534 ± 4.77 ms/yr (ΔBIC 5.698). No flag; Q′★ above 1.7e+3 (95%) if the planet raises the tide.

![All published times of Kepler-12 b](figures/Kepler-12_b_baseline.svg)

![Kepler-12 b folded, TESS](figures/Kepler-12_b_tess_fold.svg)

![Kepler-12 b folded, Kepler](figures/Kepler-12_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-12 b subtracted; 160,119 points over 1875.84 d, white noise 5966 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.67935 d | 50840 | 0.44 | 27.99 | 1 |  (1 transit with data) |
| 97.61397 d | 16910 | 5.08 | 19.01 | 2 | threshold (single event: one transit carries 58% of the SNR²) |
| 91.70588 d | 13940 | 3.93 | 15.97 | 2 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (11461 and 18846 ppm): an eclipsing binary at 183.4118 d?) |
| 92.90097 d | 7084 | 5.5 | 12.85 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ; odd/even depths differ by 9.8σ (3675 and 15643 ppm): an eclipsing binary at 185.8019 d?) |
| 90.54111 d | 8038 | 5.55 | 12.36 | 3 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-12 b subtracted; 1,092,030 points over 1470.42 d, white noise 733.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Listed: 95.27726 d (290.5 ppm, SNR 15.39, 10 transits); 63.51716 d (218.3 ppm, SNR 14.16, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.437864 d | 256 | 0.433 | 21.34 | 165 | residue |
| 76.62707 d | 285.2 | 4.26 | 16.75 | 11 | residue (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 83.5; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (335 and 225 ppm): an eclipsing binary at 153.2541 d?) |
| 96.88832 d | 224.4 | 7.22 | 16.09 | 9 | residue (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 103.9; odd/even depths differ by 12.8σ; odd/even depths differ by 12.9σ (390 and 29 ppm): an eclipsing binary at 193.7766 d?) |
| 8.875739 d | 319.5 | 0.293 | 15.56 | 82 | residue |
| 95.27726 d | 290.5 | 3.91 | 15.39 | 10 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 93.7; odd/even depths differ by 9.4σ; odd/even depths differ by 8.9σ (412 and 51 ppm): an eclipsing binary at 190.5545 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-12 b subtracted; 1,252,116 points over 5605.67 d, white noise 776.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.27983 d | 281.9 | 4.28 | 15.19 | 13 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 65.5; odd/even depths differ by 9.3σ; odd/even depths differ by 8.8σ (400 and 50 ppm): an eclipsing binary at 190.5597 d?) |
| 86.11536 d | 250.4 | 4.43 | 14.78 | 15 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 54.4; odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (387 and 140 ppm): an eclipsing binary at 172.2307 d?) |
| 75.45106 d | 161.7 | 7.84 | 14.65 | 17 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 59.2; odd/even depths differ by 9.3σ; odd/even depths differ by 9.4σ (273 and 66 ppm): an eclipsing binary at 150.9021 d?) |
| 63.51892 d | 205 | 4.74 | 14.26 | 22 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 42.0; odd/even depths differ by 13.1σ; odd/even depths differ by 13.1σ (406 and 29 ppm): an eclipsing binary at 127.0378 d?) |
| 99.71339 d | 189.8 | 5.93 | 13.16 | 13 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, 26.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (265 and 70 ppm): an eclipsing binary at 199.4268 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
