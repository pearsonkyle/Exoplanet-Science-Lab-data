# Kepler-31

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270788519 | 4 | 2 min | 71,290 | 2460313 to 2460559 |
| Kepler | kplr009347899 | 33 | 29 min, 59 s | 1,076,895 | 2454965 to 2456424 |

## Kepler-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 64 | 6.41 | 0.04070 +0.00075 −0.00072 | 89.10 +0.37 −0.30 | 0.448 +0.109 −0.166 | 28.55 +2.10 −1.95 | 5.244 +0.046 −0.042 | 1656 +61 −58 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**All missions on one line:** 64 times over 3.9 yr; T0 2455743.124619 ± 0.001290, P 20.86017868 ± 6.3e-5 d; χ²ᵣ 5.672, scatter 14.24 min (median error 6.41 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 938.97 d, half-amplitude 21.19 ± 1.23 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.11e-23.

![O − C of Kepler-31 b](figures/Kepler-31_b_oc.svg)

**Velocities:** no velocities.

![Kepler-31 b folded, Kepler](figures/Kepler-31_b_kepler_fold.svg)

## Kepler-31 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.84) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 29 | 5.89 | 0.03942 +0.00069 −0.00076 | 89.39 +0.20 −0.17 | 0.505 +0.096 −0.135 | 47.01 +3.63 −3.35 | 6.294 +0.064 −0.060 | 1554 +55 −59 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.84; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 16 windows (the model integrates over the longer exposure).

**All missions on one line:** 29 times over 4.0 yr; T0 2455784.222433 ± 0.002100, P 42.63414732 ± 2.0e-4 d; χ²ᵣ 7.753, scatter 14.67 min (median error 5.89 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1118.5 d, half-amplitude 19.08 ± 1.48 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.03e-8.

![O − C of Kepler-31 c](figures/Kepler-31_c_oc.svg)

**Velocities:** no velocities.

![Kepler-31 c folded, Kepler](figures/Kepler-31_c_kepler_fold.svg)

## Kepler-31 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 12 | 14.7 | 0.02952 +0.00071 −0.00065 | 89.77 +0.15 −0.15 | 0.311 +0.163 −0.198 | 75.87 +3.30 −5.34 | 8.650 +0.155 −0.154 | 872 +43 −38 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 12 times over 3.8 yr; T0 2455669.120782 ± 0.003270, P 87.64730766 ± 6.5e-4 d; χ²ᵣ 1.528, scatter 23.78 min (median error 14.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -93750 ± 120000 ms/yr (ΔBIC 1.554).

![O − C of Kepler-31 d](figures/Kepler-31_d_oc.svg)

**Velocities:** no velocities.

![Kepler-31 d folded, Kepler](figures/Kepler-31_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-31 b, Kepler-31 c, Kepler-31 d subtracted; 70,922 points over 246.344 d, white noise 35900 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6369707 d | 3280 | 1.69 | 6.6 | 157 | alias |
| 0.9554126 d | 4117 | 1.33 | 6.001 | 107 | alias |
| 0.796129 d | 3015 | 1.96 | 5.814 | 126 | candidate |
| 1.113704 d | 3849 | 1.58 | 5.588 | 90 | candidate |
| 1.591171 d | 4646 | 1.44 | 5.48 | 64 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-31 b, Kepler-31 c, Kepler-31 d subtracted; 1,073,937 points over 1459.46 d, white noise 1806 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.617261 d | 99.39 | 4.07 | 8.342 | 137 | threshold |
| 4.808691 d | 61.19 | 4.14 | 7.295 | 272 | alias (odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (27 and 99 ppm): an eclipsing binary at 9.6174 d?) |
| 85.20472 d | 302.1 | 2.48 | 6.799 | 16 | residue (inconsistent depths: χ²/dof 6.3) |
| 19.23467 d | 109.2 | 4.03 | 6.444 | 68 | alias |
| 28.85162 d | 127.7 | 4.25 | 6.381 | 47 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

