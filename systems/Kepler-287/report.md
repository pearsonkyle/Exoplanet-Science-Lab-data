# Kepler-287

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417660580 | 3 | 2 min | 46,653 | 2460480 to 2460559 |
| Kepler | kplr010973814 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-287 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 27.5) | — | 0.02320 +0.00115 −0.00116 | 88.59 +0.09 −0.09 | 0.853 +0.025 −0.031 | 34.71 +1.52 −1.42 | 2.523 +0.178 −0.146 | 538 +55 −52 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455703.01875 ± 0.00186, P 20.3423438 ± 0.0000899 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-287 b folded, Kepler](figures/Kepler-287_b_kepler_fold.svg)

## Kepler-287 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.9) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 26 | 9.97 | 0.03019 +0.00072 −0.00069 | 89.21 +0.05 −0.05 | 0.813 +0.020 −0.025 | 58.81 +2.53 −2.41 | 3.685 +0.095 −0.091 | 912 +44 −41 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.9; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 26 times over 3.8 yr; T0 2455633.392355 ± 0.002220, P 44.85198876 ± 2.5e-4 d; χ²ᵣ 2.603, scatter 16.33 min (median error 9.97 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 58180 ± 39400 ms/yr (ΔBIC -2.41).

![O − C of Kepler-287 c](figures/Kepler-287_c_oc.svg)

**Velocities:** no velocities.

![Kepler-287 c folded, Kepler](figures/Kepler-287_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-287 b, Kepler-287 c subtracted; 46,394 points over 79.3183 d, white noise 16970 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.53642 d | 13740 | 0.729 | 5.488 | 3 | unstable |
| 10.05987 d | 4641 | 2.24 | 5.395 | 8 | candidate |
| 26.72304 d | 5511 | 4.46 | 5.375 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.752384 d | 4590 | 0.436 | 5.23 | 39 | candidate |
| 9.64646 d | 6573 | 1.19 | 5.188 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-287 b, Kepler-287 c subtracted; 64,570 points over 1459.45 d, white noise 258.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.406109 d | 103.3 | 0.928 | 5.694 | 0 |  (0 transits with data) |
| 0.9178998 d | 42 | 0.506 | 5.522 | 0 |  (0 transits with data) |
| 14.74005 d | 99.7 | 1.27 | 5.282 | 50 | candidate |
| 5.240567 d | 69.2 | 0.975 | 5.27 | 0 |  (0 transits with data) |
| 4.597934 d | 50.21 | 1.58 | 5.206 | 283 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

