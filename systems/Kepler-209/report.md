# Kepler-209

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159652365 | 9 | 30 min, 10 min, 2 min | 88,535 | 2458683 to 2460559 |
| Kepler | kplr007115785 | 26 | 29 min, 59 s | 669,782 | 2454965 to 2456424 |

## Kepler-209 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | 73 | 8.08 | 0.02448 +0.00034 −0.00033 | 88.60 +0.10 −0.10 | 0.719 +0.024 −0.026 | 29.49 +1.04 −1.01 | 3.042 +0.037 −0.035 | 600 +17 −16 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**All missions on one line:** 73 times over 4.0 yr; T0 2455729.767177 ± 0.000609, P 16.08783742 ± 2.5e-5 d; χ²ᵣ 0.9764, scatter 7.757 min (median error 8.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4237 ± 3670 ms/yr (ΔBIC 2.957).

![O − C of Kepler-209 b](figures/Kepler-209_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-209 b folded, Kepler](figures/Kepler-209_b_kepler_fold.svg)

## Kepler-209 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 32 | 5.81 | 0.02921 +0.00042 −0.00036 | 89.73 +0.16 −0.13 | 0.265 +0.116 −0.151 | 56.39 +1.58 −2.28 | 5.627 +0.039 −0.039 | 854 +25 −21 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.9 yr; T0 2455738.336503 ± 0.001180, P 41.74934028 ± 1.2e-4 d; χ²ᵣ 3.28, scatter 9.868 min (median error 5.81 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -51910 ± 18300 ms/yr (ΔBIC -22.8).

![O − C of Kepler-209 c](figures/Kepler-209_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-209 c folded, Kepler](figures/Kepler-209_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-209 b, Kepler-209 c subtracted; 88,096 points over 1875.84 d, white noise 10310 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.15. Listed: 98.26294 d (54250 ppm, SNR 13.27, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.26294 d | 54250 | 1.68 | 13.27 | 2 | threshold (single event: one transit carries 89% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (62758 and 34535 ppm): an eclipsing binary at 196.5259 d?) |
| 83.97453 d | 58450 | 1.55 | 13.21 | 2 | alias (single event: one transit carries 88% of the SNR²) |
| 99.94676 d | 52810 | 1.68 | 13.03 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (62752 and 31053 ppm): an eclipsing binary at 199.8935 d?) |
| 65.20167 d | 33500 | 1.82 | 11.66 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 16, 5.7σ; another planet's transit or a gap's edge?)) |
| 58.47493 d | 21310 | 1.42 | 10.66 | 2 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 18, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 9.1σ (14279 and 67388 ppm): an eclipsing binary at 116.9499 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-209 b, Kepler-209 c subtracted; 668,088 points over 1459.45 d, white noise 179.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5668038 d | 31.87 | 3.37 | 19.85 | 2216 | threshold (inconsistent depths: χ²/dof 1.4) |
| 1.133627 d | 36.66 | 2.99 | 15.08 | 1106 | alias (inconsistent depths: χ²/dof 1.4; secondary eclipse at phase 0.495, 82% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 1.700376 d | 31.12 | 3.99 | 12.28 | 734 | alias (one transit deviates (epoch 565, 11.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.342, 87% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 2.26724 d | 36.37 | 3.2 | 10.99 | 554 | alias (one transit deviates (epoch 278, -3.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.500, 91% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 2.834095 d | 36.14 | 3.24 | 9.862 | 446 | alias (one transit deviates (epoch 339, 10.8σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.198, 89% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

