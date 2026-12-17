# Kepler-740

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158270511 | 3 | 2 min | 46,024 | 2460480 to 2460559 |
| Kepler | kplr009820483 | 16 | 29 min | 63,167 | 2455003 to 2456424 |

## Kepler-740 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 367 | 352 | 6.54 | 0.04693 +0.00071 −0.00071 | 87.89 +0.94 −0.83 | 0.361 +0.112 −0.153 | 9.77 +0.43 −0.55 | 2.766 +0.027 −0.026 | 2202 +68 −66 | ok, 352 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 352 times over 3.9 yr; T0 2455698.743449 ± 0.000254, P 3.58410069 ± 2.2e-6 d; χ²ᵣ 1.125, scatter 7.628 min (median error 6.54 min). No flag.

No period stands out in the O − C.

Period change (not significant): -55.28 ± 383 ms/yr (ΔBIC 5.84).

![O − C of Kepler-740 b](figures/Kepler-740_b_oc.svg)

**Velocities:** no velocities.

![Kepler-740 b folded, Kepler](figures/Kepler-740_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-740 b subtracted; 45,770 points over 79.3178 d, white noise 44890 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.55884 d | 24580 | 2.63 | 8.276 | 4 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 13.8) |
| 26.10866 d | 32840 | 2.58 | 8.083 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 9.765171 d | 15440 | 2.23 | 6.888 | 8 | alias (inconsistent depths: χ²/dof 8.1; odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (7113 and 24374 ppm): an eclipsing binary at 19.5303 d?) |
| 15.01576 d | 37230 | 0.857 | 6.648 | 3 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 4, -3.7σ; another planet's transit or a gap's edge?)) |
| 6.527107 d | 11750 | 2.73 | 6.527 | 11 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 3, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (18833 and 7261 ppm): an eclipsing binary at 13.0542 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-740 b subtracted; 62,958 points over 1421.2 d, white noise 582.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.69334 d | 241.8 | 1.03 | 5.483 | 8 | candidate |
| 1.482436 d | 127.4 | 0.387 | 5.143 | 0 |  (0 transits with data) |
| 2.63818 d | 129.4 | 0.672 | 5.11 | 0 |  (0 transits with data) |
| 2.38048 d | 106.1 | 0.858 | 5.036 | 0 |  (0 transits with data) |
| 3.693865 d | 98.64 | 1.49 | 4.993 | 350 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

