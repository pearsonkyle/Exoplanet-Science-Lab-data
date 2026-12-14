# Kepler-12

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405717754 | 13 | 30 min, 2 min, 3 min | 160,887 | 2458683 to 2460559 |
| Kepler | kplr011804465 | 30 | 29 min, 59 s | 1,094,496 | 2454954 to 2456424 |

## Kepler-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 72 | 69 | 3.08 | 0.11760 +0.00074 −0.00071 | 89.23 +0.54 −0.64 | 0.109 +0.088 −0.076 | 8.08 +0.06 −0.10 | 4.681 +0.025 −0.023 | 13829 +176 −166 | ok, 69 windows |
| Kepler | 233 | 231 | 0.248 | 0.11783 +0.00005 −0.00002 | 88.49 +0.10 −0.00 | 0.210 +0.000 −0.014 | 7.95 +0.03 −0.00 | 4.698 +0.000 −0.005 | 13885 +11 −5 | ok, not converged, 231 windows |

Kepler fit: Short cadence binned to 300 s in 165 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 300 times over 15.3 yr; T0 2455612.010057 ± 0.000013, P 4.43796290 ± 1.4e-7 d; χ²ᵣ 1.3, scatter 9.674 min (median error 0.267 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -0.3534 ± 4.77 ms/yr (ΔBIC 5.697).

![O − C of Kepler-12 b](figures/Kepler-12_b_oc.svg)

![Kepler-12 b folded, TESS](figures/Kepler-12_b_tess_fold.svg)

![Kepler-12 b folded, Kepler](figures/Kepler-12_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-12 b subtracted; 160,085 points over 1875.84 d, white noise 5966 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.67935 d | 50840 | 0.44 | 27.2 | 1 |  (1 transit with data) |
| 97.61397 d | 16910 | 5.08 | 18.8 | 2 | threshold (single event: one transit carries 58% of the SNR²) |
| 91.70588 d | 13940 | 3.93 | 15.65 | 2 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (11460 and 18846 ppm): an eclipsing binary at 183.4118 d?) |
| 92.90033 d | 7072 | 5.5 | 12.74 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.7σ (3674 and 15647 ppm): an eclipsing binary at 185.8007 d?) |
| 90.54111 d | 8037 | 5.55 | 12.27 | 3 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 7.3σ; another planet's transit or a gap's edge?)) |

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

