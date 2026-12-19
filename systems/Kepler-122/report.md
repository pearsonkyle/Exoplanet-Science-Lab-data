# Kepler-122

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122714267 | 5 | 2 min | 83,849 | 2458683 to 2460559 |
| Kepler | kplr004833421 | 39 | 29 min, 59 s | 1,414,225 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 13.57 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-122 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 52.5) | — | 0.01711 +0.00043 −0.00041 | 88.35 +0.95 −0.72 | 0.309 +0.119 −0.174 | 10.76 +0.39 −0.48 | 3.968 +0.080 −0.063 | 293 +15 −14 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 235 transits folded at one period: T0 2455693.55419 ± 0.00342, P 5.7661730 ± 0.0000468 d, 296 ppm in the fold.

Kepler fit: 55 of 220 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.729 +0.074 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.01744 +0.00097 −0.00100, i 88.93 +0.72 −0.82°, b 0.204 +0.148 −0.139, a/R★ 10.86 +0.36 −0.36 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no useful velocities.

![Kepler-122 b folded, Kepler](figures/Kepler-122_b_kepler_fold.svg)

## Kepler-122 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.3) | — | — | — | — | — | — | — | not run |
| Kepler | 101 | 101 | 2.12 | 0.04430 +0.00032 −0.00036 | 88.52 +0.26 −0.20 | 0.457 +0.047 −0.067 | 17.74 +0.62 −0.50 | 5.044 +0.021 −0.018 | 1963 +29 −32 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.3; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 77 windows (the model integrates over the longer exposure).

**All missions on one line:** 101 times over 4.0 yr; T0 2455802.225492 ± 0.000166, P 12.46600368 ± 5.4e-6 d; χ²ᵣ 1.235, scatter 3.078 min (median error 2.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1775 ± 829 ms/yr (ΔBIC -1.039).

![O − C of Kepler-122 c](figures/Kepler-122_c_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.729 +0.074 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.04398 +0.00045 −0.00047, i 88.71 +0.29 −0.24°, b 0.409 +0.061 −0.081, a/R★ 18.16 +0.60 −0.60 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no useful velocities.

![Kepler-122 c folded, Kepler](figures/Kepler-122_c_kepler_fold.svg)

## Kepler-122 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | folded (SNR 26.1) | — | 0.01720 +0.00048 −0.00051 | 88.50 +0.16 −0.16 | 0.671 +0.038 −0.047 | 25.61 +1.14 −1.10 | 4.928 +0.128 −0.118 | 296 +17 −17 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455688.35456 ± 0.00427, P 21.5871835 ± 0.000219 d, 247 ppm in the fold.

Kepler fit: 30 of 59 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.729 +0.074 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.01720 +0.00130 −0.00135, i 88.72 +0.42 −0.24°, b 0.588 +0.097 −0.190, a/R★ 26.18 +0.86 −0.86 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no useful velocities.

![Kepler-122 d folded, Kepler](figures/Kepler-122_d_kepler_fold.svg)

## Kepler-122 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 24.9) | — | 0.01644 +0.00046 −0.00052 | 89.16 +0.15 −0.13 | 0.548 +0.062 −0.079 | 37.34 +1.64 −1.49 | 6.657 +0.180 −0.177 | 270 +15 −17 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455679.90754 ± 0.00545, P 37.9953634 ± 0.000492 d, 268 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.729 +0.074 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.01814 +0.00103 −0.00110, i 88.98 +0.14 −0.12°, b 0.679 +0.067 −0.088, a/R★ 38.17 +1.26 −1.26 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no useful velocities.

![Kepler-122 e folded, Kepler](figures/Kepler-122_e_kepler_fold.svg)

## Kepler-122 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 17.9) | — | 0.01523 +0.00045 −0.00050 | 89.42 +0.13 −0.12 | 0.490 +0.077 −0.100 | 48.72 +2.26 −2.11 | 7.836 +0.226 −0.190 | 232 +14 −15 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455672.33085 ± 0.00666, P 56.2601855 ± 0.000889 d, 211 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.729 +0.074 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.01688 +0.00089 −0.00089, i 89.43 +0.15 −0.11°, b 0.492 +0.080 −0.119, a/R★ 49.58 +1.63 −1.64 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no useful velocities.

![Kepler-122 f folded, Kepler](figures/Kepler-122_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-122 b, Kepler-122 c, Kepler-122 d, Kepler-122 e, Kepler-122 f subtracted; 83,420 points over 1875.85 d, white noise 14410 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.14952 d | 4202 | 6.43 | 6.304 | 3 | residue |
| 0.9898811 d | 1555 | 1.32 | 6.298 | 118 | candidate |
| 12.45578 d | 1855 | 7.47 | 5.433 | 11 | residue |
| 4.741973 d | 3007 | 1.2 | 5.186 | 24 | candidate |
| 3.14459 d | 2494 | 1.04 | 5.135 | 38 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-122 b, Kepler-122 c, Kepler-122 d, Kepler-122 e, Kepler-122 f subtracted; 1,410,309 points over 1459.46 d, white noise 1032 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.78206 d | 173.3 | 4.59 | 8.909 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (281 and 80 ppm): an eclipsing binary at 173.5641 d?) |
| 65.08122 d | 169.2 | 3.84 | 8.829 | 18 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 9, 16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 6.7σ (329 and 69 ppm): an eclipsing binary at 130.1624 d?) |
| 64.32995 d | 126.6 | 5.94 | 8.723 | 20 | unstable (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 22.9; odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (179 and 71 ppm): an eclipsing binary at 128.6599 d?) |
| 58.31526 d | 109.6 | 5.75 | 8.133 | 23 | residue (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 14.1) |
| 43.38975 d | 121.4 | 4.25 | 8.106 | 27 | unstable (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 14, 17.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.7σ (65 and 178 ppm): an eclipsing binary at 86.7795 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-122 b, Kepler-122 c, Kepler-122 d, Kepler-122 e, Kepler-122 f subtracted; 1,493,729 points over 5594.69 d, white noise 1036 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.08252 d | 174.8 | 3.69 | 8.968 | 20 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 9, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.7σ (337 and 72 ppm): an eclipsing binary at 130.1650 d?) |
| 86.78319 d | 174.6 | 4.54 | 8.938 | 16 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (282 and 82 ppm): an eclipsing binary at 173.5664 d?) |
| 64.32906 d | 123.2 | 6.37 | 8.824 | 23 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (173 and 71 ppm): an eclipsing binary at 128.6581 d?) |
| 80.20339 d | 147.3 | 6.39 | 8.659 | 13 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 34.8; odd/even depths differ by 7.3σ; odd/even depths differ by 7.4σ (269 and 18 ppm): an eclipsing binary at 160.4068 d?) |
| 97.86946 d | 230.9 | 2.36 | 8.396 | 14 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 6, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (120 and 324 ppm): an eclipsing binary at 195.7389 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

