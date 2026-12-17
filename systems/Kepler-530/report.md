# Kepler-530

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48305629 | 12 | 30 min, 10 min, 2 min | 100,305 | 2458683 to 2460559 |
| Kepler | kplr011015108 | 19 | 29 min, 59 s | 229,420 | 2454954 to 2456424 |

## Kepler-530 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 32 | 4.24 | 0.03054 +0.00025 −0.00023 | 89.85 +0.11 −0.12 | 0.135 +0.108 −0.098 | 53.09 +0.53 −1.06 | 5.774 +0.033 −0.034 | 933 +15 −14 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 32 times over 3.9 yr; T0 2455593.976638 ± 0.000797, P 39.30944383 ± 7.6e-5 d; χ²ᵣ 2.973, scatter 6.359 min (median error 4.24 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 11800 ± 12600 ms/yr (ΔBIC 0.8403).

![O − C of Kepler-530 b](figures/Kepler-530_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-530 b folded, Kepler](figures/Kepler-530_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-530 b subtracted; 99,712 points over 1875.84 d, white noise 4565 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.78911 d | 3328 | 2.53 | 6.693 | 4 | alias (inconsistent depths: χ²/dof 9.3) |
| 86.98046 d | 6322 | 2.31 | 6.391 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 80.28965 d | 6322 | 2.31 | 6.391 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 21.01923 d | 2206 | 0.957 | 5.714 | 13 | candidate (one transit deviates (epoch 51, 4.8σ; another planet's transit or a gap's edge?)) |
| 19.519 d | 1540 | 1.88 | 5.459 | 15 | alias (one transit deviates (epoch 55, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-530 b subtracted; 228,821 points over 1470.42 d, white noise 147.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.63008 d | 135 | 2.62 | 6.956 | 14 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 6, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 47.50569 d | 72.4 | 4.29 | 6.664 | 26 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 10, 8.4σ; another planet's transit or a gap's edge?)) |
| 11.91188 d | 76.89 | 1.01 | 6.568 | 18 | candidate |
| 45.88408 d | 89.01 | 2.73 | 6.442 | 27 | alias (one transit deviates (epoch 11, 5.9σ; another planet's transit or a gap's edge?)) |
| 22.94361 d | 44.09 | 5.04 | 6.383 | 55 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 22, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

