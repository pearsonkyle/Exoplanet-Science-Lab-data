# Kepler-264

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137347078 | 8 | 30 min, 10 min, 2 min | 70,353 | 2458683 to 2460533 |
| Kepler | kplr001871056 | 32 | 29 min, 59 s | 1,038,624 | 2454954 to 2456391 |

## Kepler-264 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 29 | 21.8 | 0.01639 +0.00020 −0.00020 | 89.84 +0.12 −0.17 | 0.068 +0.072 −0.050 | 24.31 +0.24 −0.28 | 12.986 +0.114 −0.111 | 268 +7 −6 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 16 windows (the model integrates over the longer exposure).

**All missions on one line:** 29 times over 3.8 yr; T0 2455600.812280 ± 0.003690, P 40.80635700 ± 3.5e-4 d; χ²ᵣ 1.852, scatter 36.49 min (median error 21.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -49780 ± 61400 ms/yr (ΔBIC 2.149).

![O − C of Kepler-264 b](figures/Kepler-264_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-264 b folded, Kepler](figures/Kepler-264_b_kepler_fold.svg)

## Kepler-264 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 9.23) | — | 0.08293 +0.02839 −0.03091 | 89.09 +0.05 −0.06 | 1.014 +0.035 −0.049 | 63.38 +2.74 −2.50 | 6.607 +0.754 −0.631 | 6877 +5515 −4171 | ok, 4 windows |
| Kepler | 9 | 8 | 23.3 | 0.01624 +0.00038 −0.00041 | 89.86 +0.10 −0.12 | 0.150 +0.128 −0.105 | 61.62 +1.22 −1.62 | 17.357 +0.292 −0.235 | 264 +12 −13 | ok, 8 windows |

TESS: too shallow to time transit by transit; all 5 transits folded at one period: T0 2459672.90132 ± 0.00864, P 140.1024489 ± 0.00227 d, 6820 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: Short cadence binned to 300 s in 4 windows (the model integrates over the longer exposure).

**All missions on one line:** 8 times over 3.5 yr; T0 2455889.848341 ± 0.004380, P 140.10239721 ± 1.4e-3 d; χ²ᵣ 1.006, scatter 25.8 min (median error 23.3 min). No flag.

Period change (not significant): 241100 ± 287000 ms/yr (ΔBIC 1.369).

![O − C of Kepler-264 c](figures/Kepler-264_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-264 c folded, TESS](figures/Kepler-264_c_tess_fold.svg)

![Kepler-264 c folded, Kepler](figures/Kepler-264_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-264 b, Kepler-264 c subtracted; 69,962 points over 1849.77 d, white noise 3385 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.80553 d | 22570 | 3.39 | 29.45 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 45.7σ; odd/even depths differ by 46.3σ (2904 and 87213 ppm): an eclipsing binary at 155.6111 d?) |
| 80.24983 d | 28300 | 1.9 | 29.31 | 3 | threshold (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 810.5; odd/even depths differ by 33.7σ; odd/even depths differ by 34.2σ (2982 and 71260 ppm): an eclipsing binary at 160.4997 d?) |
| 98.80505 d | 22010 | 3.43 | 29.11 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 45.7σ; odd/even depths differ by 46.6σ (2572 and 86962 ppm): an eclipsing binary at 197.6101 d?) |
| 81.68187 d | 17860 | 4.39 | 28.6 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 42.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.3σ; odd/even depths differ by 47.3σ (3072 and 76586 ppm): an eclipsing binary at 163.3637 d?) |
| 84.69368 d | 18980 | 4.04 | 28.41 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 40.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 46.4σ; odd/even depths differ by 47.4σ (2500 and 80445 ppm): an eclipsing binary at 169.3874 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-264 b, Kepler-264 c subtracted; 1,035,578 points over 1437.39 d, white noise 646.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.17981 d | 87.07 | 0.622 | 6.699 | 66 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 79, 17.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 23.6959 d | 77.48 | 1.8 | 6.618 | 51 | candidate |
| 35.99982 d | 104.5 | 1.33 | 6.521 | 29 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 22, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.1σ (63 and 161 ppm): an eclipsing binary at 71.9996 d?) |
| 8.025146 d | 36.35 | 2.33 | 6.157 | 156 | candidate |
| 16.58218 d | 60 | 1.73 | 6.073 | 73 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

