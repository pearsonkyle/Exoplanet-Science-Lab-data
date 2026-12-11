# Kepler-1036

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27396869 | 13 | 30 min, 10 min, 3 min, 2 min | 128,509 | 2458683 to 2460584 |
| Kepler | kplr011769890 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1036 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.5) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | 10 | 15 | 0.02384 +0.00077 −0.00074 | 89.81 +0.09 −0.06 | 0.376 +0.109 −0.176 | 115.77 +4.18 −4.49 | 7.708 +0.309 −0.273 | 568 +37 −35 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.4 yr; T0 2455735.744296 ± 0.007640, P 122.87926453 ± 2.5e-3 d; χ²ᵣ 7.038, scatter 54.73 min (median error 15 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 656400 ± 445000 ms/yr (ΔBIC -13.03).

![O − C of Kepler-1036 b](figures/Kepler-1036_b_oc.svg)

![Kepler-1036 b folded, Kepler](figures/Kepler-1036_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1036 b subtracted; 127,821 points over 1900.97 d, white noise 6877 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.19917 d | 7855 | 1.99 | 8.978 | 3 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.9σ (6502 and 16436 ppm): an eclipsing binary at 190.3983 d?) |
| 63.32127 d | 5045 | 2.56 | 7.96 | 5 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.4) |
| 79.84043 d | 4639 | 2.35 | 7.858 | 5 | alias (single event: one transit carries 58% of the SNR²) |
| 87.67321 d | 5379 | 2.35 | 7.842 | 4 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 13, -3.0σ; another planet's transit or a gap's edge?)) |
| 80.88005 d | 6187 | 2.34 | 7.83 | 3 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1036 b subtracted; 64,545 points over 1459.45 d, white noise 174.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.786 d | 146.5 | 2.29 | 6.538 | 17 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 8, 6.8σ; another planet's transit or a gap's edge?)) |
| 87.63595 d | 147.5 | 2.34 | 6.42 | 15 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 7, 7.0σ; another planet's transit or a gap's edge?)) |
| 46.43963 d | 78.71 | 3.94 | 6.178 | 30 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 13, 8.0σ; another planet's transit or a gap's edge?)) |
| 17.06843 d | 91.67 | 1.15 | 6.169 | 26 | alias |
| 68.92255 d | 97.1 | 3.66 | 6.13 | 21 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 9, 7.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

