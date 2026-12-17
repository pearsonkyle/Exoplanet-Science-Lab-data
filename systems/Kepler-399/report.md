# Kepler-399

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172373693 | 4 | 2 min | 74,112 | 2460313 to 2460559 |
| Kepler | kplr005480640 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-399 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 11) | — | 0.01281 +0.00076 −0.00067 | 89.05 +0.63 −1.01 | 0.452 +0.272 −0.286 | 27.39 +3.19 −6.00 | 3.626 +0.173 −0.168 | 164 +20 −17 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 101 transits folded at one period: T0 2455691.01975 ± 0.00349, P 14.4254454 ± 0.00012 d, 151 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-399 b folded, Kepler](figures/Kepler-399_b_kepler_fold.svg)

## Kepler-399 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 17.1) | — | 0.02136 +0.00229 −0.00184 | 89.21 +0.50 −0.57 | 0.752 +0.141 −0.378 | 54.29 +20.33 −16.92 | 2.650 +0.142 −0.151 | 456 +103 −75 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455703.23974 ± 0.0021, P 26.6758833 ± 0.000133 d, 400 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-399 c folded, Kepler](figures/Kepler-399_c_kepler_fold.svg)

## Kepler-399 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.79) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 22 | 14.2 | 0.02754 +0.00122 −0.00101 | 89.57 +0.25 −0.31 | 0.521 +0.207 −0.275 | 69.57 +9.34 −13.24 | 5.641 +0.142 −0.132 | 759 +69 −55 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 4.0 yr; T0 2455552.077910 ± 0.002290, P 58.03354009 ± 3.3e-4 d; χ²ᵣ 1.425, scatter 18.53 min (median error 14.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 60010 ± 56200 ms/yr (ΔBIC 1.468).

![O − C of Kepler-399 d](figures/Kepler-399_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-399 d folded, Kepler](figures/Kepler-399_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-399 b, Kepler-399 c, Kepler-399 d subtracted; 73,786 points over 246.345 d, white noise 24130 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.37487 d | 6705 | 2.26 | 5.972 | 8 | candidate |
| 13.1901 d | 12040 | 0.696 | 5.926 | 8 | candidate |
| 6.198113 d | 6994 | 0.891 | 5.507 | 16 | candidate |
| 9.297486 d | 9012 | 0.73 | 5.395 | 11 | candidate |
| 7.215912 d | 8239 | 0.723 | 5.239 | 13 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-399 b, Kepler-399 c, Kepler-399 d subtracted; 64,570 points over 1459.45 d, white noise 319.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.923321 d | 83.2 | 1.18 | 5.854 | 109 | candidate |
| 4.469513 d | 114.4 | 0.474 | 5.482 | 0 |  (0 transits with data) |
| 25.43426 d | 181.3 | 1.02 | 5.389 | 5 | alias |
| 5.08294 d | 96.71 | 0.733 | 5.323 | 0 |  (0 transits with data) |
| 4.609774 d | 97.03 | 0.628 | 5.173 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

