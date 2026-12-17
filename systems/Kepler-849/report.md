# Kepler-849

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659078 | 11 | 30 min, 10 min, 2 min | 97,271 | 2458683 to 2460559 |
| Kepler | kplr011027624 | 18 | 29 min, 59 s | 162,910 | 2454954 to 2456391 |

## Kepler-849 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 46.5 | 0.04049 +0.00236 −0.00231 | 89.93 +0.05 −0.06 | 0.185 +0.157 −0.128 | 136.20 +4.29 −4.76 | 24.227 +0.834 −0.876 | 1639 +197 −182 | ok, 1 window |
| Kepler | 4 | 4 | 2.54 | 0.04127 +0.00041 −0.00024 | 89.91 +0.06 −0.06 | 0.226 +0.131 −0.154 | 137.32 +3.22 −5.45 | 24.044 +0.100 −0.080 | 1703 +34 −20 | ok, 4 windows |

**All missions on one line:** 5 times over 15.1 yr; T0 2455800.095170 ± 0.002550, P 394.62587709 ± 2.2e-3 d; χ²ᵣ 7.453, scatter 5.986 min (median error 2.54 min). Flags: excess scatter.

![O − C of Kepler-849 b](figures/Kepler-849_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 4 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04131 +0.00040 −0.00027, i 89.91 +0.05 −0.05°, P 394.62559942 d (+7.6e-4 −7.1e-4), converged. Each mission alone: Kepler 0.0412734 ± 0.000324, TESS 0.04049 ± 0.00234 (0.33σ apart).

**Velocities:** no useful velocities.

![Kepler-849 b folded, TESS](figures/Kepler-849_b_tess_fold.svg)

![Kepler-849 b folded, Kepler](figures/Kepler-849_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-849 b subtracted; 96,716 points over 1875.84 d, white noise 3331 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.66. Listed: 82.00873 d (24580 ppm, SNR 21.35, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.40206 d | 780100 | 0.578 | 50.5 | 0 |  (0 transits with data) |
| 70.01366 d | 65460 | 0.525 | 33.84 | 1 | threshold (1 transit with data) |
| 79.29189 d | 58900 | 0.525 | 31.83 | 1 | threshold (1 transit with data) |
| 58.39318 d | 61470 | 0.525 | 31.52 | 1 | threshold (1 transit with data) |
| 65.26293 d | 59200 | 0.525 | 31.36 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-849 b subtracted; 162,301 points over 1437.39 d, white noise 100.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8878744 d | 16.08 | 0.647 | 5.801 | 83 | alias |
| 16.28718 d | 34.51 | 2.81 | 5.698 | 72 | candidate |
| 3.473558 d | 23.5 | 1.16 | 5.642 | 120 | alias |
| 6.104386 d | 17.23 | 3.59 | 5.374 | 202 | alias |
| 4.309661 d | 21.13 | 1.67 | 5.358 | 276 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

