# Kepler-149

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120638033 | 7 | 30 min, 10 min, 2 min | 50,329 | 2458683 to 2460533 |
| Kepler | kplr003217264 | 18 | 29 min, 59 s | 221,693 | 2454965 to 2456424 |

## Kepler-149 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 3.22 | 0.04209 +0.00050 −0.00049 | 89.30 +0.12 −0.11 | 0.487 +0.058 −0.071 | 39.79 +1.56 −1.45 | 5.163 +0.032 −0.032 | 1772 +42 −41 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 43 times over 3.9 yr; T0 2455748.415418 ± 0.000343, P 29.19897713 ± 2.2e-5 d; χ²ᵣ 1.168, scatter 3.424 min (median error 3.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2718 ± 4160 ms/yr (ΔBIC 3.263).

![O − C of Kepler-149 b](figures/Kepler-149_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-149 b folded, Kepler](figures/Kepler-149_b_kepler_fold.svg)

## Kepler-149 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 12.2) | — | 0.01377 +0.00059 −0.00059 | 89.74 +0.17 −0.14 | 0.277 +0.137 −0.178 | 60.89 +2.09 −1.80 | 6.726 +0.235 −0.286 | 190 +17 −16 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455683.26282 ± 0.00533, P 55.3286282 ± 0.000701 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-149 c folded, Kepler](figures/Kepler-149_c_kepler_fold.svg)

## Kepler-149 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 6 | 5.23 | 0.04348 +0.00100 −0.00103 | 89.59 +0.02 −0.02 | 0.872 +0.012 −0.014 | 123.45 +4.52 −4.10 | 5.667 +0.128 −0.123 | 1891 +88 −89 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 2.6 yr; T0 2455564.340360 ± 0.001490, P 160.02010679 ± 7.1e-4 d; χ²ᵣ 1.032, scatter 4.613 min (median error 5.23 min). No flag.

![O − C of Kepler-149 d](figures/Kepler-149_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-149 d folded, Kepler](figures/Kepler-149_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-149 b, Kepler-149 c, Kepler-149 d subtracted; 50,056 points over 1849.77 d, white noise 9594 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.83335 d | 6167 | 3.28 | 7.617 | 4 | candidate |
| 23.68816 d | 6047 | 2.47 | 6.844 | 7 | alias (single event: one transit carries 54% of the SNR²) |
| 21.99583 d | 4507 | 2.23 | 6.311 | 9 | alias |
| 13.11831 d | 7006 | 0.656 | 6.147 | 11 | alias |
| 5.177954 d | 1817 | 3.25 | 6.076 | 36 | candidate (inconsistent depths: χ²/dof 2.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-149 b, Kepler-149 c, Kepler-149 d subtracted; 220,989 points over 1459.46 d, white noise 214.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.145488 d | 83.68 | 0.189 | 6.813 | 100 | candidate |
| 46.01224 d | 136.7 | 2.06 | 6.137 | 27 | alias |
| 55.26136 d | 124.3 | 3.28 | 6.135 | 22 | residue |
| 9.393204 d | 104.8 | 0.692 | 5.79 | 11 | candidate |
| 5.342213 d | 63.93 | 1 | 5.639 | 30 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

