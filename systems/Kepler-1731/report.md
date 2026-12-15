# Kepler-1731

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137099260 | 8 | 2 min, 10 min | 108,913 | 2458683 to 2460533 |
| Kepler | kplr001026957 | 17 | 29 min, 59 s | 99,684 | 2454954 to 2456424 |

## Kepler-1731 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.84) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | 58 | 2.23 | 0.04117 +0.00161 −0.00125 | 88.78 +0.03 −0.04 | 0.952 +0.003 −0.003 | 44.66 +1.02 −1.27 | 1.570 +0.036 −0.027 | 1695 +135 −101 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 58 times over 4.0 yr; T0 2455674.140490 ± 0.000212, P 21.76129658 ± 1.1e-5 d; χ²ᵣ 1.182, scatter 2.573 min (median error 2.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3582 ± 1840 ms/yr (ΔBIC -0.4422).

![O − C of Kepler-1731 b](figures/Kepler-1731_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1731 b folded, Kepler](figures/Kepler-1731_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1731 b subtracted; 108,416 points over 1849.78 d, white noise 7379 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.9047 d | 5346 | 2.29 | 9.238 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 57.93577 d | 5588 | 2.11 | 9.143 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 43.45041 d | 5292 | 2.29 | 9.044 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 34.76558 d | 3991 | 2.3 | 8.883 | 5 | candidate |
| 49.52155 d | 4132 | 5.79 | 8.633 | 2 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 22, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.5σ (3365 and 24423 ppm): an eclipsing binary at 99.0431 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1731 b subtracted; 99,287 points over 1470.42 d, white noise 110.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.72166 d | 58.29 | 6.44 | 9.765 | 40 | candidate (inconsistent depths: χ²/dof 8.4) |
| 21.79064 d | 53.49 | 4.88 | 9.685 | 60 | residue (inconsistent depths: χ²/dof 8.6) |
| 98.75514 d | 94.25 | 6.12 | 9.046 | 13 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 27.9) |
| 40.69902 d | 72.82 | 4.5 | 8.632 | 30 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 12.4) |
| 42.32889 d | 56.55 | 6.6 | 8.606 | 31 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 14.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

