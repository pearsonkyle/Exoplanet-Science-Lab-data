# Kepler-170

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120253745 | 7 | 2 min | 122,050 | 2459391 to 2460533 |
| Kepler | kplr006266741 | 25 | 29 min, 59 s | 842,724 | 2454965 to 2456391 |

## Kepler-170 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | 100 | 7.67 | 0.02635 +0.00030 −0.00029 | 89.35 +0.42 −0.43 | 0.194 +0.121 −0.123 | 17.12 +0.28 −0.53 | 3.568 +0.026 −0.025 | 694 +16 −15 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 68 windows (the model integrates over the longer exposure).

**All missions on one line:** 100 times over 3.9 yr; T0 2455843.158251 ± 0.000630, P 7.93056765 ± 1.2e-5 d; χ²ᵣ 1.696, scatter 10.07 min (median error 7.67 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 353.5 ± 2080 ms/yr (ΔBIC 4.556).

![O − C of Kepler-170 b](figures/Kepler-170_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-170 b folded, Kepler](figures/Kepler-170_b_kepler_fold.svg)

## Kepler-170 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | 46 | 8.98 | 0.02593 +0.00038 −0.00044 | 89.05 +0.18 −0.15 | 0.470 +0.056 −0.074 | 28.27 +1.10 −1.00 | 4.107 +0.046 −0.043 | 672 +20 −23 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 3.8 yr; T0 2455796.499188 ± 0.000973, P 16.66592424 ± 3.8e-5 d; χ²ᵣ 1.537, scatter 14.75 min (median error 8.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8578 ± 6350 ms/yr (ΔBIC 1.019).

![O − C of Kepler-170 c](figures/Kepler-170_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-170 c folded, Kepler](figures/Kepler-170_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-170 b, Kepler-170 c subtracted; 121,496 points over 1142.48 d, white noise 12520 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.34664 d | 10990 | 1.19 | 7.087 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 68.92168 d | 4526 | 4.92 | 7.058 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 76.02519 d | 4524 | 4.53 | 6.556 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 64.70839 d | 5144 | 4.94 | 6.536 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 24.52379 d | 3515 | 2.44 | 5.935 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-170 b, Kepler-170 c subtracted; 840,468 points over 1426.42 d, white noise 1162 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.35457 d | 301.4 | 2.09 | 9.404 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (414 and 124 ppm): an eclipsing binary at 110.7091 d?) |
| 72.78364 d | 368.8 | 2.11 | 9.039 | 9 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (101 and 598 ppm): an eclipsing binary at 145.5673 d?) |
| 99.56984 d | 308 | 3.63 | 8.759 | 7 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 6, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 5.6σ (108 and 506 ppm): an eclipsing binary at 199.1397 d?) |
| 34.40863 d | 261.3 | 1.49 | 8.478 | 22 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 18, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 73.50649 d | 284 | 2.1 | 7.488 | 11 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (105 and 559 ppm): an eclipsing binary at 147.0130 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

