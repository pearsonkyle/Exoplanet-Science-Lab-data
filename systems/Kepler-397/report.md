# Kepler-397

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271963778 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr006878240 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-397 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 10.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455716.71024 ± 0.00138, P 22.2508165 ± 0.0000748 d, 574 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-397 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 10 | 4.81 | 0.06959 +0.00138 −0.00186 | 89.69 +0.05 −0.04 | 0.704 +0.045 −0.072 | 128.46 +9.82 −7.60 | 6.480 +0.113 −0.109 | 4842 +194 −255 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.7 yr; T0 2455744.181306 ± 0.003330, P 135.49789046 ± 1.0e-3 d; χ²ᵣ 9.505, scatter 13.35 min (median error 4.81 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 63840 ± 168000 ms/yr (ΔBIC 0.9222).

![O − C of Kepler-397 c](figures/Kepler-397_c_oc.svg)

**Velocities:** no velocities.

![Kepler-397 c folded, Kepler](figures/Kepler-397_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-397 b, Kepler-397 c subtracted; 74,309 points over 246.344 d, white noise 81910 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.53798 d | 41390 | 1.74 | 6.12 | 5 | unstable (single event: one transit carries 62% of the SNR²) |
| 20.20644 d | 51780 | 1.09 | 6.077 | 5 | unstable (single event: one transit carries 65% of the SNR²) |
| 12.59622 d | 49850 | 0.51 | 5.525 | 9 | candidate (single event: one transit carries 51% of the SNR²) |
| 21.19601 d | 56870 | 0.879 | 5.497 | 4 | unstable (single event: one transit carries 77% of the SNR²) |
| 9.468167 d | 33250 | 0.921 | 5.494 | 11 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-397 b, Kepler-397 c subtracted; 62,949 points over 1421.19 d, white noise 595.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.425503 d | 214.3 | 0.704 | 5.87 | 0 |  (0 transits with data) |
| 19.30098 d | 302.3 | 1.17 | 5.676 | 25 | candidate |
| 1.573177 d | 153.4 | 0.365 | 5.609 | 0 |  (0 transits with data) |
| 12.92184 d | 303.4 | 0.744 | 5.586 | 0 |  (0 transits with data) |
| 10.27335 d | 240.3 | 0.871 | 5.365 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

