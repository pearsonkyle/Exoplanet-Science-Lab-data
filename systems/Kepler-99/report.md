# Kepler-99

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169462917 | 8 | 30 min, 2 min | 113,394 | 2458683 to 2460559 |
| Kepler | kplr006063220 | 39 | 29 min, 59 s | 1,414,223 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 5.87 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.736 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 8.503 mmag (an upper bound).

## Kepler-99 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 4.56) | — | — | — | — | — | — | — | not run |
| Kepler | 272 | 226 | 6.39 | 0.01911 +0.00032 −0.00031 | 88.87 +0.61 −0.52 | 0.286 +0.114 −0.151 | 14.50 +0.48 −0.63 | 2.375 +0.018 −0.018 | 365 +12 −12 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.56; 7.1 and above the same search at other phases are needed).

Kepler fit: 76 of 226 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 226 times over 4.0 yr; T0 2455769.033463 ± 0.000305, P 4.60357482 ± 3.8e-6 d; χ²ᵣ 1.302, scatter 9.213 min (median error 6.39 min). No flag.

No period stands out in the O − C.

Period change (not significant): 586 ± 581 ms/yr (ΔBIC 4.095).

![O − C of Kepler-99 b](figures/Kepler-99_b_oc.svg)

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1110 m/s, mass < 7.721 M Jup (95%), e held. The catalogue: K 2.91 m/s, 0.019 M Jup, e 0.

![Kepler-99 b folded, Kepler](figures/Kepler-99_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-99 b subtracted; 112,938 points over 1875.84 d, white noise 5813 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.5. Listed: 88.79384 d (22570 ppm, SNR 40.16, 2 transits); 66.59538 d (22550 ppm, SNR 40.12, 2 transits); 75.44376 d (21050 ppm, SNR 38.46, 2 transits); 92.21977 d (19330 ppm, SNR 36.86, 3 transits); 69.16483 d (19310 ppm, SNR 36.82, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.40221 d | 87350 | 5.29 | 81.14 | 1 | threshold (1 transit with data; odd/even depths differ by 31.9σ (7946 and 87763 ppm): an eclipsing binary at 188.8044 d?; odd/even transits offset by 156.9 min (23.4σ): an eccentric eclipsing binary at 188.8044 d?) |
| 97.77739 d | 87750 | 5.31 | 80.94 | 1 | threshold (1 transit with data; odd/even depths differ by 66.2σ (-97 and 87600 ppm): an eclipsing binary at 195.5548 d?) |
| 88.79384 d | 22570 | 4.15 | 40.16 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 61.7σ; another planet's transit or a gap's edge?)) |
| 66.59538 d | 22550 | 4.15 | 40.12 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 61.7σ; another planet's transit or a gap's edge?)) |
| 75.44376 d | 21050 | 4.15 | 38.46 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 62.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-99 b subtracted; 1,409,665 points over 1459.46 d, white noise 552.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 93.689 d (136.8 ppm, SNR 9.629, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.689 d | 136.8 | 4.72 | 9.629 | 14 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 6, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.9σ (67 and 205 ppm): an eclipsing binary at 187.3780 d?) |
| 48.33503 d | 79.43 | 5.83 | 9.288 | 27 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (108 and 52 ppm): an eclipsing binary at 96.6701 d?) |
| 59.12463 d | 103.9 | 5.59 | 9.136 | 17 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 10, 24.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.3σ (49 and 171 ppm): an eclipsing binary at 118.2493 d?) |
| 72.50318 d | 122.6 | 4.24 | 8.843 | 16 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 41.7; odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (23 and 217 ppm): an eclipsing binary at 145.0064 d?) |
| 65.9021 d | 116.9 | 3.49 | 8.042 | 20 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 35.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-99 b subtracted; 1,523,239 points over 5594.7 d, white noise 573.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.50362 d | 90.98 | 6.78 | 10.19 | 19 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 56.1; odd/even depths differ by 9.7σ; odd/even depths differ by 9.2σ (9 and 176 ppm): an eclipsing binary at 145.0072 d?) |
| 58.62064 d | 64.99 | 7.43 | 8.741 | 24 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 10, 30.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (30 and 95 ppm): an eclipsing binary at 117.2413 d?) |
| 77.34369 d | 75.77 | 6.92 | 8.47 | 20 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 8, 29.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 5.3σ (29 and 123 ppm): an eclipsing binary at 154.6874 d?) |
| 55.89362 d | 51.85 | 8.42 | 8.454 | 28 | alias (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 35.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (72 and 34 ppm): an eclipsing binary at 111.7872 d?) |
| 75.60975 d | 96.57 | 4.82 | 7.875 | 18 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, 24.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (49 and 135 ppm): an eclipsing binary at 151.2195 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

