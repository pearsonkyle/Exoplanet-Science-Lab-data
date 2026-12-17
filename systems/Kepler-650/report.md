# Kepler-650

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158934047 | 5 | 2 min | 80,909 | 2460313 to 2460559 |
| Kepler | kplr008878187 | 18 | 29 min, 59 s | 582,143 | 2455003 to 2456391 |

## Kepler-650 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 218 | 195 | 9.24 | 0.02048 +0.00041 −0.00031 | 87.64 +1.56 −2.18 | 0.256 +0.197 −0.168 | 6.18 +0.18 −0.47 | 3.722 +0.036 −0.029 | 419 +17 −13 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler fit: 65 of 195 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 195 times over 3.8 yr; T0 2455768.835538 ± 0.000470, P 3.03214732 ± 3.4e-6 d; χ²ᵣ 1.335, scatter 11.75 min (median error 9.24 min). No flag.

No period stands out in the O − C.

Period change (not significant): -276.6 ± 556 ms/yr (ΔBIC 4.942).

![O − C of Kepler-650 b](figures/Kepler-650_b_oc.svg)

**Velocities:** no velocities.

![Kepler-650 b folded, Kepler](figures/Kepler-650_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-650 b subtracted; 80,432 points over 246.344 d, white noise 14040 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.16217 d | 6924 | 1.03 | 6.225 | 6 | candidate |
| 8.449385 d | 5506 | 0.724 | 5.823 | 13 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 27, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.4σ (8485 and 2063 ppm): an eclipsing binary at 16.8988 d?) |
| 1.083338 d | 1725 | 0.799 | 5.52 | 104 | candidate |
| 1.988775 d | 2467 | 0.695 | 5.415 | 56 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 116, 11.4σ; another planet's transit or a gap's edge?)) |
| 5.969887 d | 4450 | 0.628 | 5.261 | 18 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 38, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.6σ (1412 and 7466 ppm): an eclipsing binary at 11.9398 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-650 b subtracted; 580,446 points over 1388.16 d, white noise 790.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.8364 d | 277.6 | 1.94 | 8.096 | 7 | alias (inconsistent depths: χ²/dof 9.6; odd/even depths differ by 4.3σ; odd/even depths differ by 4.8σ (688 and 217 ppm): an eclipsing binary at 199.6728 d?) |
| 98.38699 d | 137.9 | 9.39 | 7.926 | 5 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 6, 4.2σ; another planet's transit or a gap's edge?)) |
| 83.89737 d | 151.9 | 4.82 | 7.198 | 7 | residue (single event: one transit carries 62% of the SNR²) |
| 88.1114 d | 206.2 | 1.87 | 6.386 | 8 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 11, 4.7σ; another planet's transit or a gap's edge?)) |
| 57.00749 d | 108.4 | 4.29 | 6.049 | 11 | residue (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 10, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

