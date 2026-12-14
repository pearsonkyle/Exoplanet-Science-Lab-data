# Kepler-113

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298834019 | 12 | 30 min, 2 min, 3 min | 157,406 | 2458711 to 2460559 |
| Kepler | kplr012252424 | 41 | 29 min, 59 s | 1,534,597 | 2454954 to 2456424 |

## Kepler-113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | folded (SNR 7.75) | — | 0.02871 +0.00233 −0.00225 | 88.53 +0.84 −0.62 | 0.404 +0.158 −0.230 | 15.73 +0.56 −0.62 | 2.167 +0.155 −0.161 | 824 +139 −124 | ok, 57 windows |
| Kepler | 243 | 239 | 5.01 | 0.02471 +0.00028 −0.00028 | 89.56 +0.31 −0.42 | 0.116 +0.105 −0.080 | 15.00 +0.15 −0.27 | 2.462 +0.017 −0.016 | 610 +14 −14 | ok, 60 windows |

TESS: too shallow to time transit by transit; all 71 transits folded at one period: T0 2459634.72839 ± 0.00283, P 4.7539719 ± 0.0000252 d, 872 ppm in the fold.

Kepler fit: 60 of 239 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 239 times over 4.0 yr; T0 2455688.909450 ± 0.000201, P 4.75400382 ± 2.5e-6 d; χ²ᵣ 0.9792, scatter 5.513 min (median error 5.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): 142.2 ± 408 ms/yr (ΔBIC 5.355).

![O − C of Kepler-113 b](figures/Kepler-113_b_oc.svg)

![Kepler-113 b folded, TESS](figures/Kepler-113_b_tess_fold.svg)

![Kepler-113 b folded, Kepler](figures/Kepler-113_b_kepler_fold.svg)

## Kepler-113 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 5.43) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | 130 | 3.68 | 0.02862 +0.00039 −0.00040 | 88.88 +0.19 −0.19 | 0.470 +0.056 −0.066 | 24.15 +0.86 −0.90 | 2.583 +0.019 −0.016 | 819 +23 −23 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.43; 7.1 and above the same search at other phases are needed).

Kepler fit: 65 of 130 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 130 times over 4.0 yr; T0 2455659.944843 ± 0.000221, P 8.92508316 ± 5.3e-6 d; χ²ᵣ 1.117, scatter 4.635 min (median error 3.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): 854.9 ± 835 ms/yr (ΔBIC 3.697).

![O − C of Kepler-113 c](figures/Kepler-113_c_oc.svg)

![Kepler-113 c folded, Kepler](figures/Kepler-113_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-113 b, Kepler-113 c subtracted; 156,559 points over 1847.82 d, white noise 5360 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.88318 d | 10750 | 0.775 | 7.941 | 1 |  (1 transit with data) |
| 66.01577 d | 3473 | 2.56 | 7.554 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ (2534 and 6334 ppm): an eclipsing binary at 132.0315 d?) |
| 74.78341 d | 8037 | 1.21 | 7.378 | 1 |  (1 transit with data) |
| 72.39727 d | 4167 | 1.99 | 7.072 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |
| 81.54899 d | 7848 | 0.763 | 7.07 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-113 b, Kepler-113 c subtracted; 1,530,543 points over 1470.43 d, white noise 835.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Listed: 67.75356 d (277.8 ppm, SNR 10.6, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75356 d | 277.8 | 1.41 | 10.6 | 16 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 41.5; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (458 and 105 ppm): an eclipsing binary at 135.5071 d?) |
| 87.41122 d | 251.1 | 2.04 | 10.24 | 12 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (380 and 71 ppm): an eclipsing binary at 174.8224 d?) |
| 53.15855 d | 203 | 1.53 | 9.544 | 22 | threshold (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (303 and 107 ppm): an eclipsing binary at 106.3171 d?) |
| 42.7467 d | 137.3 | 2.85 | 9.229 | 24 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 12, 24.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (79 and 209 ppm): an eclipsing binary at 85.4934 d?) |
| 45.16241 d | 156.7 | 1.93 | 8.931 | 25 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 29.9; odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (243 and 81 ppm): an eclipsing binary at 90.3248 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

