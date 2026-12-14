# Kepler-126

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008292840 | 42 | 29 min, 59 s | 1,546,308 | 2454954 to 2456424 |

## Kepler-126 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 123 | 111 | 9.89 | 0.01010 +0.00015 −0.00018 | 88.46 +0.24 −0.20 | 0.414 +0.044 −0.059 | 15.40 +0.31 −0.29 | 4.793 +0.094 −0.050 | 102 +3 −4 | ok, 37 windows |

Kepler fit: 37 of 111 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 111 times over 3.9 yr; T0 2455782.471464 ± 0.000818, P 10.49569210 ± 2.4e-5 d; χ²ᵣ 2.284, scatter 17.12 min (median error 9.89 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4546 ± 4080 ms/yr (ΔBIC 1.871).

![O − C of Kepler-126 b](figures/Kepler-126_b_oc.svg)

![Kepler-126 b folded, Kepler](figures/Kepler-126_b_kepler_fold.svg)

## Kepler-126 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 61 | 51 | 8.79 | 0.01084 +0.00010 −0.00010 | 88.58 +0.08 −0.07 | 0.623 +0.020 −0.022 | 25.08 +0.50 −0.50 | 5.305 +0.029 −0.030 | 117 +2 −2 | ok, 51 windows |

Kepler fit: Short cadence binned to 300 s in 42 windows (the model integrates over the longer exposure).

**All missions on one line:** 51 times over 3.8 yr; T0 2455738.735559 ± 0.001110, P 21.86971628 ± 6.5e-5 d; χ²ᵣ 2.039, scatter 29.9 min (median error 8.79 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2557 ± 11600 ms/yr (ΔBIC 3.832).

![O − C of Kepler-126 c](figures/Kepler-126_c_oc.svg)

![Kepler-126 c folded, Kepler](figures/Kepler-126_c_kepler_fold.svg)

## Kepler-126 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | 15 | 3.6 | 0.01721 +0.00012 −0.00012 | 89.77 +0.07 −0.05 | 0.285 +0.059 −0.083 | 69.53 +1.49 −1.41 | 10.760 +0.037 −0.034 | 296 +4 −4 | ok, 15 windows |

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 3.8 yr; T0 2455780.024591 ± 0.001160, P 100.28285920 ± 3.0e-4 d; χ²ᵣ 3.787, scatter 7.294 min (median error 3.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -79900 ± 45400 ms/yr (ΔBIC -9.004).

![O − C of Kepler-126 d](figures/Kepler-126_d_oc.svg)

![Kepler-126 d folded, Kepler](figures/Kepler-126_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-126 b, Kepler-126 c, Kepler-126 d subtracted; 1,539,940 points over 1470.43 d, white noise 156.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.36595 d | 50.96 | 1.2 | 8.191 | 33 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 38, 28.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.6σ (23 and 81 ppm): an eclipsing binary at 76.7319 d?) |
| 92.25178 d | 50.65 | 5.38 | 7.913 | 12 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 8.4σ; another planet's transit or a gap's edge?)) |
| 61.79554 d | 46.52 | 2.56 | 7.423 | 20 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 23, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (68 and 28 ppm): an eclipsing binary at 123.5911 d?) |
| 51.023 d | 38.61 | 2.61 | 6.987 | 26 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 23.8; odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (12 and 63 ppm): an eclipsing binary at 102.0460 d?) |
| 3.558875 d | 13.21 | 1.08 | 6.598 | 314 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 413, 32.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

