# Kepler-1775

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120892579 | 7 | 30 min, 10 min, 2 min | 50,112 | 2458683 to 2460533 |
| Kepler | kplr003629967 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1775 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.11) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 15 | 12.3 | 0.02293 +0.00124 −0.00158 | 89.17 +0.30 −0.27 | 0.820 +0.065 −0.149 | 56.49 +16.06 −10.29 | 7.113 +0.225 −0.199 | 526 +58 −70 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.5 yr; T0 2455587.700578 ± 0.002960, P 85.65343853 ± 6.8e-4 d; χ²ᵣ 2.052, scatter 15.86 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 142100 ± 116000 ms/yr (ΔBIC -0.3899).

![O − C of Kepler-1775 b](figures/Kepler-1775_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1775 b folded, Kepler](figures/Kepler-1775_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1775 b subtracted; 49,829 points over 1849.77 d, white noise 4713 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.67315 d | 17650 | 4.61 | 19.54 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 16.3σ; another planet's transit or a gap's edge?)) |
| 86.5632 d | 17430 | 4.61 | 19.37 | 2 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 16.5σ; another planet's transit or a gap's edge?)) |
| 80.3057 d | 15250 | 4.62 | 18.88 | 2 | unstable (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 17.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.8σ; odd/even depths differ by 20.9σ (42716 and 4928 ppm): an eclipsing binary at 160.6114 d?) |
| 50.22225 d | 16730 | 4.52 | 18.42 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.0σ; odd/even depths differ by 21.0σ (3033 and 43226 ppm): an eclipsing binary at 100.4445 d?) |
| 70.3095 d | 17440 | 4.16 | 18.38 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 10, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.8σ; odd/even depths differ by 20.8σ (3214 and 44867 ppm): an eclipsing binary at 140.6190 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1775 b subtracted; 64,568 points over 1459.45 d, white noise 146.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.27977 d | 109.8 | 4.38 | 6.41 | 14 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 9, 7.3σ; another planet's transit or a gap's edge?)) |
| 75.72177 d | 81.72 | 6.44 | 6.133 | 15 | candidate |
| 10.31426 d | 30.25 | 4.9 | 5.82 | 132 | candidate |
| 43.32638 d | 80.48 | 2.96 | 5.81 | 31 | candidate |
| 17.05661 d | 52.26 | 2.66 | 5.774 | 79 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

