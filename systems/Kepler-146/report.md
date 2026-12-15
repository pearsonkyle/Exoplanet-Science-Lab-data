# Kepler-146

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138569990 | 8 | 2 min | 147,436 | 2459391 to 2460559 |
| Kepler | kplr003656121 | 18 | 29 min, 59 s | 299,847 | 2454965 to 2456424 |

## Kepler-146 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.37) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 33 | 6.64 | 0.02894 +0.00036 −0.00040 | 89.33 +0.12 −0.11 | 0.487 +0.055 −0.071 | 41.36 +1.54 −1.51 | 5.220 +0.048 −0.048 | 837 +21 −23 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 33 times over 3.9 yr; T0 2455598.921562 ± 0.000859, P 31.15882156 ± 7.2e-5 d; χ²ᵣ 1.304, scatter 9.646 min (median error 6.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): -465 ± 11500 ms/yr (ΔBIC 3.494).

![O − C of Kepler-146 b](figures/Kepler-146_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-146 b folded, Kepler](figures/Kepler-146_b_kepler_fold.svg)

## Kepler-146 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 10 | 12.3 | 0.02540 +0.00060 −0.00058 | 89.52 +0.05 −0.04 | 0.632 +0.037 −0.050 | 75.04 +2.67 −2.55 | 6.329 +0.150 −0.152 | 645 +31 −29 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.2 yr; T0 2455494.070971 ± 0.005280, P 76.73375898 ± 1.4e-3 d; χ²ᵣ 3.849, scatter 35.68 min (median error 12.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -123300 ± 238000 ms/yr (ΔBIC 1.266).

![O − C of Kepler-146 c](figures/Kepler-146_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-146 c folded, Kepler](figures/Kepler-146_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-146 b, Kepler-146 c subtracted; 146,865 points over 1168.55 d, white noise 10640 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.27512 d | 2494 | 1.94 | 6.484 | 18 | candidate |
| 69.16434 d | 9962 | 1.27 | 6.452 | 2 | unstable (single event: one transit carries 56% of the SNR²) |
| 44.26518 d | 9930 | 1.27 | 6.433 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 58.98886 d | 6354 | 2.91 | 6.266 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 86.21375 d | 5857 | 2.08 | 6.202 | 3 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-146 b, Kepler-146 c subtracted; 298,916 points over 1459.46 d, white noise 198.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.65493 d | 253.2 | 2.9 | 8.343 | 9 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?)) |
| 69.39168 d | 200 | 2.03 | 6.606 | 13 | unstable (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (323 and 127 ppm): an eclipsing binary at 138.7834 d?) |
| 26.02031 d | 84.37 | 3.17 | 5.993 | 40 | alias |
| 3.794334 d | 52.34 | 1.21 | 5.915 | 150 | alias |
| 7.588689 d | 70.81 | 1.14 | 5.591 | 60 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

