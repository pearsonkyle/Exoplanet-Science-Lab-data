# Kepler-1521

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137817355 | 9 | 30 min, 2 min | 148,167 | 2458683 to 2460559 |
| Kepler | kplr002581554 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1521 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 28 | 15.3 | 0.03295 +0.00077 −0.00080 | 89.39 +0.04 −0.04 | 0.757 +0.024 −0.027 | 71.33 +2.29 −2.56 | 3.552 +0.097 −0.088 | 1086 +51 −52 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

**All missions on one line:** 28 times over 4.0 yr; T0 2455668.361632 ± 0.008660, P 47.14891129 ± 9.0e-4 d; χ²ᵣ 23.16, scatter 132.8 min (median error 15.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 5270 ± 143000 ms/yr (ΔBIC 3.301).

![O − C of Kepler-1521 b](figures/Kepler-1521_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1521 b folded, Kepler](figures/Kepler-1521_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1521 b subtracted; 147,592 points over 1875.84 d, white noise 4440 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.10224 d | 116400 | 0.706 | 40.85 | 0 | threshold (0 transits with data) |
| 76.08087 d | 94620 | 1.1 | 40.82 | 1 | threshold (1 transit with data) |
| 89.57513 d | 23880 | 0.786 | 21.58 | 1 | threshold (1 transit with data) |
| 94.09257 d | 20410 | 0.789 | 19.98 | 2 | alias |
| 89.08514 d | 15950 | 2.03 | 18.38 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1521 b subtracted; 64,909 points over 1470.42 d, white noise 118.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.15441 d | 362.4 | 6.2 | 16.87 | 30 | residue (inconsistent depths: χ²/dof 34.3) |
| 3.91587 d | 63.84 | 17.7 | 15.74 | 347 | threshold (inconsistent depths: χ²/dof 3.0) |
| 94.43291 d | 387.5 | 10.2 | 14.84 | 15 | residue (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 73.6; odd/even depths differ by 6.7σ; odd/even depths differ by 6.4σ (535 and 201 ppm): an eclipsing binary at 188.8658 d?) |
| 81.17804 d | 296.6 | 13.7 | 13.85 | 15 | residue (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 55.6; odd/even depths differ by 6.8σ; odd/even depths differ by 6.4σ (165 and 445 ppm): an eclipsing binary at 162.3561 d?) |
| 92.34519 d | 527 | 5.53 | 12.45 | 10 | threshold (inconsistent depths: χ²/dof 38.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

