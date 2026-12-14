# Kepler-139

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123450224 | 9 | 30 min, 10 min, 2 min | 63,307 | 2458683 to 2460533 |
| Kepler | kplr008008067 | 32 | 29 min, 59 s | 1,021,577 | 2454965 to 2456424 |

## Kepler-139 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | 80 | 5.31 | 0.02150 +0.00050 −0.00028 | 89.13 +0.61 −0.63 | 0.351 +0.193 −0.237 | 22.99 +1.38 −2.34 | 5.033 +0.032 −0.023 | 462 +22 −12 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 44 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 4.0 yr; T0 2455711.832924 ± 0.000449, P 15.77111972 ± 2.0e-5 d; χ²ᵣ 1.476, scatter 8.654 min (median error 5.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2195 ± 3170 ms/yr (ΔBIC 3.674).

![O − C of Kepler-139 b](figures/Kepler-139_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-139 b folded, Kepler](figures/Kepler-139_b_kepler_fold.svg)

## Kepler-139 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 6.39 | 0.02418 +0.00083 −0.00169 | 89.48 +0.24 −0.12 | 0.811 +0.054 −0.217 | 89.05 +31.45 −11.55 | 8.395 +0.164 −0.147 | 585 +41 −79 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.4 yr; T0 2455785.464541 ± 0.006580, P 157.06672804 ± 2.9e-3 d; χ²ᵣ 22.59, scatter 25.24 min (median error 6.39 min). Flags: excess scatter.

Period change (not significant): -949400 ± 613000 ms/yr (ΔBIC -52.11).

![O − C of Kepler-139 c](figures/Kepler-139_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-139 c folded, Kepler](figures/Kepler-139_c_kepler_fold.svg)

## Kepler-139 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.94) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 39) | — | 0.01785 +0.00062 −0.00097 | 86.28 +0.69 −0.59 | 0.940 +0.014 −0.030 | 14.47 +2.77 −1.79 | 1.520 +0.060 −0.051 | 319 +22 −34 | ok, not converged, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 185 transits folded at one period: T0 2455695.34947 ± 0.0012, P 7.3057076 ± 0.0000209 d, 242 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-139 d folded, Kepler](figures/Kepler-139_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-139 b, Kepler-139 c, Kepler-139 d subtracted; 62,904 points over 1849.77 d, white noise 2727 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.3156 d | 605300 | 0.351 | 189.5 | 1 | residue (1 transit with data) |
| 66.14084 d | 600700 | 0.351 | 188.8 | 1 | residue (1 transit with data) |
| 73.85212 d | 591700 | 0.351 | 187.3 | 1 | residue (1 transit with data) |
| 75.34432 d | 581100 | 0.351 | 185.8 | 1 | residue (1 transit with data) |
| 49.23505 d | 198500 | 0.351 | 108.7 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 123.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 151.7σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-139 b, Kepler-139 c, Kepler-139 d subtracted; 1,018,249 points over 1459.45 d, white noise 487.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.683703 d | 9.65 | 6.43 | 7.783 | 747 | threshold (inconsistent depths: χ²/dof 2.2) |
| 6.751183 d | 16.42 | 7.88 | 7.547 | 186 | threshold (inconsistent depths: χ²/dof 1.8) |
| 5.085123 d | 15.48 | 6.08 | 6.997 | 251 | alias (inconsistent depths: χ²/dof 2.0) |
| 8.419278 d | 17.98 | 7.21 | 6.996 | 150 | alias (inconsistent depths: χ²/dof 2.1) |
| 3.812069 d | 31.64 | 1.06 | 6.401 | 201 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

