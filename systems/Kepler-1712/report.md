# Kepler-1712

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48503881 | 11 | 30 min, 2 min | 147,188 | 2458683 to 2460559 |
| Kepler | kplr011852982 | 23 | 29 min, 59 s | 690,073 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 10.36 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.3 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 5.273 mmag (an upper bound).

## Kepler-1712 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | 61 | 6.27 | 0.03289 +0.00054 −0.00053 | 88.60 +0.11 −0.11 | 0.782 +0.024 −0.025 | 32.05 +1.52 −1.56 | 2.222 +0.041 −0.037 | 1082 +36 −34 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 61 times over 4.0 yr; T0 2455718.692654 ± 0.000610, P 13.81504760 ± 2.4e-5 d; χ²ᵣ 1.499, scatter 8.426 min (median error 6.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1586 ± 3450 ms/yr (ΔBIC 3.795).

![O − C of Kepler-1712 b](figures/Kepler-1712_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 8313 m/s, mass < 69.35 M Jup (95%), e held.

![Kepler-1712 b folded, Kepler](figures/Kepler-1712_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1712 b subtracted; 146,416 points over 1875.84 d, white noise 9403 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.86. Listed: 91.16501 d (28510 ppm, SNR 16.73, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.95996 d | 39220 | 0.412 | 18.25 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, -7.7σ; another planet's transit or a gap's edge?)) |
| 87.51132 d | 39470 | 0.344 | 17.73 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 8, -7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.6σ; odd/even depths differ by 10.8σ (60779 and 12936 ppm): an eclipsing binary at 175.0226 d?) |
| 66.89822 d | 37200 | 0.374 | 17.36 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 10, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.3σ; odd/even depths differ by 11.3σ (59313 and 10420 ppm): an eclipsing binary at 133.7964 d?) |
| 91.16501 d | 28510 | 0.411 | 16.73 | 3 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 96.1) |
| 86.51915 d | 38680 | 0.339 | 16.42 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, -9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.9σ; odd/even depths differ by 11.4σ (61022 and 6115 ppm): an eclipsing binary at 173.0383 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1712 b subtracted; 688,565 points over 1459.45 d, white noise 290.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.19816 d | 236.9 | 5.13 | 8.411 | 11 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 17.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (72 and 365 ppm): an eclipsing binary at 176.3963 d?) |
| 5.942658 d | 141.9 | 1.12 | 8.289 | 100 | threshold |
| 81.92796 d | 289 | 3.94 | 8.173 | 10 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 6.7σ; another planet's transit or a gap's edge?)) |
| 69.81639 d | 212.8 | 4.75 | 8.05 | 14 | threshold (inconsistent depths: χ²/dof 8.8) |
| 61.7328 d | 161.6 | 6.6 | 7.675 | 14 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 15.0; odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (53 and 270 ppm): an eclipsing binary at 123.4656 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1712 b subtracted; 835,256 points over 5594.69 d, white noise 1406 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.65247 d | 176.8 | 2.5 | 6.319 | 28 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 1, 9.7σ; another planet's transit or a gap's edge?)) |
| 57.20609 d | 284.2 | 1.21 | 5.931 | 17 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (125 and 441 ppm): an eclipsing binary at 114.4122 d?) |
| 38.8162 d | 270 | 0.83 | 5.709 | 18 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 22, 10.6σ; another planet's transit or a gap's edge?)) |
| 19.06828 d | 156.8 | 0.988 | 5.153 | 36 | alias |
| 17.27945 d | 148.9 | 0.956 | 4.972 | 38 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

