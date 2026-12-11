# Kepler-103

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121865656 | 9 | 30 min, 2 min | 146,844 | 2458683 to 2460533 |
| Kepler | kplr004914423 | 38 | 29 min, 59 s | 1,393,808 | 2454954 to 2456424 |

## Kepler-103 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | 74 | 3.94 | 0.02215 +0.00019 −0.00012 | 87.80 +0.07 −0.04 | 0.801 +0.005 −0.011 | 18.82 +0.34 −0.23 | 4.642 +0.013 −0.015 | 491 +8 −5 | ok, not converged, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 60 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 74 times over 4.0 yr; T0 2455677.653198 ± 0.000318, P 15.96532591 ± 1.4e-5 d; χ²ᵣ 1.127, scatter 4.529 min (median error 3.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2405 ± 2310 ms/yr (ΔBIC 3.079).

![O − C of Kepler-103 b](figures/Kepler-103_b_oc.svg)

![Kepler-103 b folded, Kepler](figures/Kepler-103_b_kepler_fold.svg)

## Kepler-103 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 2 | 36.3 | 0.03277 +0.00236 −0.00272 | 89.64 +0.06 −0.05 | 0.621 +0.077 −0.105 | 95.74 +1.60 −1.70 | 12.079 +1.034 −0.863 | 1074 +160 −171 | ok, 2 windows |
| Kepler | 7 | 7 | 2.68 | 0.03326 +0.00018 −0.00017 | 89.71 +0.02 −0.02 | 0.492 +0.024 −0.027 | 95.57 +1.62 −1.46 | 13.345 +0.038 −0.038 | 1106 +12 −11 | ok, 7 windows |

Kepler fit: Short cadence binned to 300 s in 5 windows (the model integrates over the longer exposure).

**All missions on one line:** 9 times over 14.3 yr; T0 2455667.158606 ± 0.004630, P 179.60844155 ± 2.0e-3 d; χ²ᵣ 43.54, scatter 47.05 min (median error 2.78 min). Flags: excess scatter.

Period change (not significant): -78640 ± 77500 ms/yr (ΔBIC -42.64).

![O − C of Kepler-103 c](figures/Kepler-103_c_oc.svg)

![Kepler-103 c folded, TESS](figures/Kepler-103_c_tess_fold.svg)

![Kepler-103 c folded, Kepler](figures/Kepler-103_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-103 b, Kepler-103 c subtracted; 146,237 points over 1849.75 d, white noise 3227 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.71618 d | 1132 | 11.3 | 9.765 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 22, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (504 and 1461 ppm): an eclipsing binary at 161.4324 d?) |
| 61.28385 d | 2052 | 5.19 | 9.678 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 29, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (3001 and 1240 ppm): an eclipsing binary at 122.5677 d?) |
| 68.79408 d | 1469 | 9.56 | 9.581 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 26, 3.3σ; another planet's transit or a gap's edge?)) |
| 85.7459 d | 1050 | 8.74 | 9.017 | 4 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 21, 6.7σ; another planet's transit or a gap's edge?)) |
| 62.99889 d | 1531 | 7.41 | 8.943 | 3 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 28, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (611 and 2669 ppm): an eclipsing binary at 125.9978 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-103 b, Kepler-103 c subtracted; 1,390,057 points over 1470.42 d, white noise 359.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 82.87019 d (117.8 ppm, SNR 11.92, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.87019 d | 117.8 | 3.27 | 11.92 | 13 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 75.3; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (70 and 173 ppm): an eclipsing binary at 165.7404 d?) |
| 69.06318 d | 102.7 | 2.61 | 10.59 | 17 | threshold (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 72.0; odd/even depths differ by 9.3σ; odd/even depths differ by 9.4σ (209 and 25 ppm): an eclipsing binary at 138.1264 d?) |
| 34.52871 d | 69.58 | 3 | 10.24 | 30 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 37.1) |
| 61.21038 d | 88.19 | 3.22 | 10.05 | 17 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 29.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (141 and 38 ppm): an eclipsing binary at 122.4208 d?) |
| 41.44665 d | 63.35 | 3.35 | 9.361 | 27 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 35.3; odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (101 and 30 ppm): an eclipsing binary at 82.8933 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

