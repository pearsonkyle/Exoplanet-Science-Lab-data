# Kepler-117

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299032847 | 5 | 2 min | 79,563 | 2460313 to 2460559 |
| Kepler | kplr010723750 | 43 | 29 min, 59 s | 1,666,018 | 2454965 to 2456424 |

## Kepler-117 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 64 | 2.75 | 0.04596 +0.00036 −0.00030 | 88.66 +0.12 −0.14 | 0.471 +0.037 −0.035 | 19.31 +0.28 −0.41 | 7.292 +0.028 −0.017 | 2112 +34 −27 | ok, not converged, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 58 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 64 times over 3.9 yr; T0 2455730.658533 ± 0.000786, P 18.79592992 ± 3.8e-5 d; χ²ᵣ 10.64, scatter 9.015 min (median error 2.75 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 50.647 d, half-amplitude 8.094 ± 0.497 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000239 (near the sampling: an alias is possible).

![O − C of Kepler-117 b](figures/Kepler-117_b_oc.svg)

![Kepler-117 b folded, Kepler](figures/Kepler-117_b_kepler_fold.svg)

## Kepler-117 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.01) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | 27 | 1.32 | 0.07004 +0.00031 −0.00028 | 89.56 +0.09 −0.08 | 0.300 +0.046 −0.055 | 37.62 +0.59 −0.58 | 10.875 +0.024 −0.023 | 4906 +44 −40 | ok, not converged, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.01; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 27 times over 3.9 yr; T0 2455730.488015 ± 0.000237, P 50.79033551 ± 3.0e-5 d; χ²ᵣ 1.785, scatter 1.746 min (median error 1.32 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7341 ± 4750 ms/yr (ΔBIC -0.9665).

![O − C of Kepler-117 c](figures/Kepler-117_c_oc.svg)

![Kepler-117 c folded, Kepler](figures/Kepler-117_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-117 b, Kepler-117 c subtracted; 79,086 points over 246.343 d, white noise 12590 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.231937 d | 611.9 | 6.26 | 5.931 | 94 | candidate |
| 3.830463 d | 2066 | 2.05 | 5.824 | 25 | candidate |
| 13.29851 d | 5280 | 0.912 | 5.532 | 7 | candidate |
| 15.86298 d | 4315 | 1.91 | 5.481 | 5 | candidate |
| 12.78484 d | 6420 | 0.682 | 5.435 | 7 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-117 b, Kepler-117 c subtracted; 1,661,434 points over 1459.46 d, white noise 1055 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Listed: 85.20074 d (290.6 ppm, SNR 9.454, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20074 d | 290.6 | 1.99 | 9.454 | 16 | threshold (inconsistent depths: χ²/dof 16.9) |
| 81.5478 d | 158 | 4.05 | 7.136 | 15 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 9.5) |
| 32.66029 d | 112 | 2.98 | 6.92 | 38 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 10.1σ; another planet's transit or a gap's edge?)) |
| 46.76793 d | 138.1 | 2.53 | 6.572 | 28 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 10, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (59 and 227 ppm): an eclipsing binary at 93.5359 d?) |
| 21.30022 d | 113.5 | 1.65 | 6.564 | 60 | alias (inconsistent depths: χ²/dof 5.2; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (166 and 60 ppm): an eclipsing binary at 42.6004 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

