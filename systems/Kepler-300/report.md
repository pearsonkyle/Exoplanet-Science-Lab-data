# Kepler-300

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27458633 | 4 | 2 min | 66,400 | 2460313 to 2460559 |
| Kepler | kplr011037335 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-300 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 29.3) | — | 0.01951 +0.00100 −0.00097 | 86.44 +0.20 −0.20 | 0.918 +0.011 −0.015 | 14.76 +0.73 −0.64 | 2.394 +0.135 −0.082 | 381 +40 −37 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 139 transits folded at one period: T0 2455697.52497 ± 0.00185, P 10.4463621 ± 0.000046 d, 288 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-300 b folded, Kepler](figures/Kepler-300_b_kepler_fold.svg)

## Kepler-300 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 33 | 16.1 | 0.02174 +0.00036 −0.00031 | 89.71 +0.20 −0.24 | 0.188 +0.138 −0.127 | 36.33 +0.84 −1.26 | 8.555 +0.114 −0.096 | 473 +16 −14 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 33 times over 3.9 yr; T0 2455712.437326 ± 0.002000, P 40.71510684 ± 1.9e-4 d; χ²ᵣ 1.149, scatter 22.56 min (median error 16.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 42560 ± 32300 ms/yr (ΔBIC 1.498).

![O − C of Kepler-300 c](figures/Kepler-300_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-300 c folded, Kepler](figures/Kepler-300_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-300 b, Kepler-300 c subtracted; 65,945 points over 246.343 d, white noise 13600 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.81944 d | 6925 | 1.73 | 6.75 | 4 | candidate |
| 30.94944 d | 9763 | 1.68 | 6.374 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 3.830999 d | 3471 | 0.984 | 6.229 | 25 | candidate |
| 1.915461 d | 2522 | 0.915 | 6.102 | 49 | alias |
| 0.7202405 d | 2586 | 0.31 | 5.808 | 125 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-300 b, Kepler-300 c subtracted; 64,568 points over 1459.45 d, white noise 206.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.685282 d | 77.55 | 0.569 | 6.016 | 0 |  (0 transits with data) |
| 28.59882 d | 129.3 | 1.21 | 5.889 | 22 | candidate |
| 7.922253 d | 46.51 | 2.31 | 5.669 | 172 | candidate |
| 15.84451 d | 62.8 | 2.37 | 5.529 | 86 | alias |
| 6.728879 d | 62.18 | 0.974 | 5.321 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

