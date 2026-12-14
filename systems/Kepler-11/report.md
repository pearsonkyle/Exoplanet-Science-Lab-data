# Kepler-11

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169175503 | 9 | 2 min, 10 min | 119,173 | 2458683 to 2460559 |
| Kepler | kplr006541920 | 45 | 29 min, 59 s | 1,787,009 | 2454965 to 2456424 |

## Kepler-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | folded (SNR 41.8) | — | 0.01585 +0.00037 −0.00042 | 89.05 +0.35 −0.24 | 0.308 +0.073 −0.111 | 18.55 +0.37 −0.41 | 4.107 +0.075 −0.060 | 251 +12 −13 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455692.78395 ± 0.00366, P 10.3040635 ± 0.0000896 d, 235 ppm in the fold.

Kepler fit: 42 of 125 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-11 b folded, Kepler](figures/Kepler-11_b_kepler_fold.svg)

## Kepler-11 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | 90 | 4.87 | 0.02556 +0.00022 −0.00021 | 89.52 +0.30 −0.24 | 0.178 +0.084 −0.110 | 21.68 +0.27 −0.43 | 4.520 +0.019 −0.020 | 653 +11 −11 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 87 windows (the model integrates over the longer exposure).

Kepler fit: 45 of 90 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 90 times over 3.9 yr; T0 2455752.672209 ± 0.000525, P 13.02491785 ± 1.7e-5 d; χ²ᵣ 2.642, scatter 7.805 min (median error 4.87 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 230.79 d, half-amplitude 6.955 ± 0.656 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.39e-10.

![O − C of Kepler-11 c](figures/Kepler-11_c_oc.svg)

![Kepler-11 c folded, Kepler](figures/Kepler-11_c_kepler_fold.svg)

## Kepler-11 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 54 | 4.64 | 0.02803 +0.00026 −0.00023 | 89.61 +0.22 −0.16 | 0.215 +0.080 −0.117 | 31.37 +0.54 −0.66 | 5.532 +0.026 −0.024 | 786 +14 −13 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 53 windows (the model integrates over the longer exposure).

**All missions on one line:** 54 times over 3.9 yr; T0 2455798.192051 ± 0.000735, P 22.68714797 ± 4.2e-5 d; χ²ᵣ 2.802, scatter 9.568 min (median error 4.64 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 3754 ± 7330 ms/yr (ΔBIC 3.254).

![O − C of Kepler-11 d](figures/Kepler-11_d_oc.svg)

![Kepler-11 d folded, Kepler](figures/Kepler-11_d_kepler_fold.svg)

## Kepler-11 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | 37 | 2.99 | 0.03730 +0.00027 −0.00027 | 88.89 +0.04 −0.04 | 0.768 +0.011 −0.011 | 39.57 +0.81 −0.78 | 4.331 +0.026 −0.025 | 1391 +20 −20 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**All missions on one line:** 37 times over 3.9 yr; T0 2455723.057502 ± 0.000839, P 31.99547751 ± 6.9e-5 d; χ²ᵣ 6.159, scatter 8.594 min (median error 2.99 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1166 ± 11400 ms/yr (ΔBIC 3.547).

![O − C of Kepler-11 e](figures/Kepler-11_e_oc.svg)

![Kepler-11 e folded, Kepler](figures/Kepler-11_e_kepler_fold.svg)

## Kepler-11 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | 27 | 8.92 | 0.02249 +0.00028 −0.00027 | 89.47 +0.05 −0.05 | 0.469 +0.034 −0.038 | 50.66 +0.97 −1.05 | 6.381 +0.050 −0.042 | 506 +12 −12 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 27 times over 4.0 yr; T0 2455711.640762 ± 0.002630, P 46.68594308 ± 3.2e-4 d; χ²ᵣ 5.159, scatter 19.86 min (median error 8.92 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 545.02 d, half-amplitude 27.49 ± 2.63 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.33e-8.

![O − C of Kepler-11 f](figures/Kepler-11_f_oc.svg)

![Kepler-11 f folded, Kepler](figures/Kepler-11_f_kepler_fold.svg)

## Kepler-11 g

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 4.02 | 0.03028 +0.00024 −0.00020 | 89.97 +0.02 −0.03 | 0.034 +0.037 −0.024 | 83.88 +0.44 −0.42 | 9.550 +0.044 −0.051 | 917 +14 −12 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 12 times over 3.6 yr; T0 2455830.559227 ± 0.000810, P 118.37863653 ± 2.6e-4 d; χ²ᵣ 0.9098, scatter 3.359 min (median error 4.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 54830 ± 42700 ms/yr (ΔBIC 0.834).

![O − C of Kepler-11 g](figures/Kepler-11_g_oc.svg)

![Kepler-11 g folded, Kepler](figures/Kepler-11_g_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-11 b, Kepler-11 c, Kepler-11 d, Kepler-11 e, Kepler-11 f, Kepler-11 g subtracted; 118,698 points over 1875.85 d, white noise 9218 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.45981 d | 12480 | 3.41 | 9.571 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 0.7180729 d | 680.4 | 2.38 | 7.712 | 316 | threshold (inconsistent depths: χ²/dof 2.1) |
| 0.957426 d | 706 | 2.59 | 7.265 | 238 | alias (inconsistent depths: χ²/dof 1.9) |
| 2.157131 d | 899.2 | 2.99 | 6.592 | 104 | candidate (inconsistent depths: χ²/dof 2.4) |
| 1.196767 d | 796.5 | 2.06 | 6.492 | 191 | candidate (inconsistent depths: χ²/dof 2.0) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-11 b, Kepler-11 c, Kepler-11 d, Kepler-11 e, Kepler-11 f, Kepler-11 g subtracted; 1,781,963 points over 1459.46 d, white noise 839.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.45167 d | 131.6 | 2.43 | 7.795 | 23 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 17, 8.8σ; another planet's transit or a gap's edge?)) |
| 64.43531 d | 85.22 | 4.27 | 6.493 | 21 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 11.6σ; another planet's transit or a gap's edge?)) |
| 93.36788 d | 70.9 | 8.89 | 6.45 | 14 | residue |
| 55.48513 d | 76.61 | 5 | 6.316 | 21 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 17, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ (113 and 36 ppm): an eclipsing binary at 110.9703 d?) |
| 9.538849 d | 51.72 | 1.34 | 5.317 | 128 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

