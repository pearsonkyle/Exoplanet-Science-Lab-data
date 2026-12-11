# Kepler-1020

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63362217 | 9 | 30 min, 10 min, 3 min | 51,299 | 2458683 to 2460533 |
| Kepler | kplr009651234 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1020 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 6.64 | 0.02766 +0.00039 −0.00043 | 89.70 +0.03 −0.03 | 0.550 +0.042 −0.042 | 106.06 +3.05 −3.12 | 6.051 +0.089 −0.081 | 765 +22 −24 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.7 yr; T0 2455698.496062 ± 0.001220, P 96.91508149 ± 3.0e-4 d; χ²ᵣ 1.035, scatter 6.318 min (median error 6.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): 28170 ± 48700 ms/yr (ΔBIC 2.362).

![O − C of Kepler-1020 b](figures/Kepler-1020_b_oc.svg)

![Kepler-1020 b folded, Kepler](figures/Kepler-1020_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1020 b subtracted; 51,057 points over 1849.77 d, white noise 7711 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.26895 d | 11650 | 2.07 | 8.273 | 3 | residue (single event: one transit carries 58% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (9187 and 20428 ppm): an eclipsing binary at 190.5379 d?) |
| 84.5613 d | 17240 | 0.843 | 7.81 | 2 | candidate |
| 61.79406 d | 10580 | 2.07 | 7.506 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 52.36617 d | 8320 | 2.41 | 7.331 | 4 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 57.9767 d | 14310 | 1.91 | 7.309 | 2 | candidate (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1020 b subtracted; 64,559 points over 1459.45 d, white noise 183.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.1866 d | 173.8 | 1.83 | 6.446 | 15 | candidate |
| 38.09262 d | 81.44 | 3.41 | 6.201 | 35 | candidate (one transit deviates (epoch 21, 5.1σ; another planet's transit or a gap's edge?)) |
| 28.29697 d | 99.58 | 1.68 | 6.173 | 46 | candidate |
| 45.66797 d | 132 | 1.48 | 6.148 | 30 | candidate |
| 15.88729 d | 75.78 | 1.5 | 6.024 | 81 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

