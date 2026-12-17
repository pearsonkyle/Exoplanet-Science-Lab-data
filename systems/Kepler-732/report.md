# Kepler-732

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164555597 | 9 | 2 min | 153,307 | 2459391 to 2460559 |
| Kepler | kplr009388479 | 22 | 29 min, 59 s | 456,852 | 2454965 to 2456424 |

## Kepler-732 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 6.16) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | 137 | 4.44 | 0.04351 +0.00054 −0.00055 | 89.30 +0.27 −0.23 | 0.353 +0.095 −0.132 | 28.98 +1.18 −1.24 | 2.452 +0.022 −0.018 | 1893 +47 −47 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 31 windows (the model integrates over the longer exposure).

**All missions on one line:** 137 times over 4.0 yr; T0 2455721.502137 ± 0.000274, P 9.46782482 ± 6.8e-6 d; χ²ᵣ 1.296, scatter 5.943 min (median error 4.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): -422.3 ± 1050 ms/yr (ΔBIC 4.71).

![O − C of Kepler-732 b](figures/Kepler-732_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-732 b folded, Kepler](figures/Kepler-732_b_kepler_fold.svg)

## Kepler-732 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 239 | part by part | — | 0.04322 +0.00230 −0.00231 | 85.72 +1.30 −1.09 | 0.450 +0.089 −0.124 | 5.99 +0.28 −0.26 | 1.093 +0.028 −0.024 | 1868 +204 −195 | ok, 236 windows |
| Kepler | 1416 | folded (SNR 80.8) | — | 0.02388 +0.00055 −0.00058 | 87.10 +1.58 −1.29 | 0.300 +0.116 −0.159 | 5.93 +0.21 −0.25 | 1.131 +0.015 −0.015 | 570 +26 −28 | ok, 158 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459433.05745 ± null, P 0.9052638 ± 0.0000602 d, 677 ppm in the fold.

Kepler: too shallow to time transit by transit; all 1527 transits folded at one period: T0 2455694.47544 ± 0.000982, P 0.8930398 ± 0.00000208 d, 629 ppm in the fold.

Kepler fit: 158 of 315 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-732 c folded, TESS](figures/Kepler-732_c_tess_fold.svg)

![Kepler-732 c folded, Kepler](figures/Kepler-732_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-732 b, Kepler-732 c subtracted; 152,474 points over 1168.25 d, white noise 13180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.19552 d | 9732 | 0.895 | 6.62 | 4 | alias (single event: one transit carries 54% of the SNR²) |
| 42.09762 d | 6948 | 1.07 | 6.366 | 6 | alias |
| 22.88367 d | 5767 | 0.89 | 5.489 | 8 | candidate |
| 10.06029 d | 2544 | 1.47 | 5.205 | 22 | unstable |
| 0.8194378 d | 1480 | 0.361 | 5.15 | 255 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-732 b, Kepler-732 c subtracted; 455,798 points over 1459.45 d, white noise 361.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8930355 d | 74.33 | 0.953 | 8.909 | 315 | residue (inconsistent depths: χ²/dof 3.9) |
| 50.0084 d | 263.1 | 3.32 | 8.036 | 26 | threshold (inconsistent depths: χ²/dof 3.8) |
| 1.786061 d | 97.45 | 0.857 | 7.854 | 160 | residue (inconsistent depths: χ²/dof 3.8) |
| 25.00722 d | 226.1 | 2.24 | 7.792 | 51 | alias (inconsistent depths: χ²/dof 2.9) |
| 26.79072 d | 151.3 | 4.59 | 7.453 | 47 | alias (inconsistent depths: χ²/dof 2.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

