# Kepler-19

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122375047 | 7 | 30 min, 2 min | 109,504 | 2458683 to 2460533 |
| Kepler | kplr002571238 | 43 | 29 min, 59 s | 1,680,649 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.231 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 9.855 mmag (an upper bound).

## Kepler-19 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 7.06) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | 127 | 1.97 | — | — | — | — | — | — | no posterior, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.06; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 122 windows (the model integrates over the longer exposure).

Kepler fit: 64 of 127 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 127 times over 4.0 yr; T0 2455665.517697 ± 0.000255, P 9.28697585 ± 6.6e-6 d; χ²ᵣ 4.538, scatter 4.086 min (median error 1.97 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 312.2 d, half-amplitude 5.283 ± 0.252 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 4.45e-38.

![O − C of Kepler-19 b](figures/Kepler-19_b_oc.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-19 b subtracted; 109,076 points over 1849.75 d, white noise 2382 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.331484 d | 422.7 | 0.417 | 6.082 | 114 | candidate |
| 3.235776 d | 479.1 | 0.668 | 5.556 | 46 | candidate |
| 1.356013 d | 299.8 | 0.64 | 5.337 | 114 | candidate |
| 5.127236 d | 654.3 | 0.409 | 4.984 | 31 | candidate |
| 6.129312 d | 333.8 | 1.95 | 4.866 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-19 b subtracted; 1,675,410 points over 1470.43 d, white noise 338.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Listed: 78.35434 d (152.8 ppm, SNR 10.16, 14 transits); 96.76065 d (163 ppm, SNR 9.341, 12 transits); 70.2302 d (63.21 ppm, SNR 8.694, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.35434 d | 152.8 | 1.1 | 10.16 | 14 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 18, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (64 and 228 ppm): an eclipsing binary at 156.7087 d?) |
| 96.76065 d | 163 | 0.897 | 9.341 | 12 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 28.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (260 and 68 ppm): an eclipsing binary at 193.5213 d?) |
| 87.76714 d | 122.5 | 1.25 | 8.703 | 14 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 16, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (64 and 193 ppm): an eclipsing binary at 175.5343 d?) |
| 70.2302 d | 63.21 | 3.58 | 8.694 | 17 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 44.6) |
| 91.52566 d | 92.5 | 1.81 | 8.27 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 16, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (48 and 130 ppm): an eclipsing binary at 183.0513 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-19 b subtracted; 1,785,327 points over 5579.6 d, white noise 342.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.23047 d | 57.37 | 3.58 | 8.348 | 19 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 43.9) |
| 90.62638 d | 55 | 3.95 | 7.766 | 14 | alias (inconsistent depths: χ²/dof 7.8; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (20 and 85 ppm): an eclipsing binary at 181.2528 d?) |
| 76.36944 d | 61.72 | 2.67 | 7.304 | 18 | candidate (one transit deviates (epoch 10, 4.9σ; another planet's transit or a gap's edge?)) |
| 38.18581 d | 42 | 2.92 | 7.166 | 32 | alias |
| 35.11582 d | 31.6 | 3.78 | 6.839 | 39 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 21.0; odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (54 and 12 ppm): an eclipsing binary at 70.2316 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

