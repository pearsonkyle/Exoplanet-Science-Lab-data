# Kepler-1936

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159451957 | 8 | 30 min, 10 min, 2 min | 77,577 | 2458711 to 2460533 |
| Kepler | kplr008686373 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1936 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | 11 | 14.9 | 0.02055 +0.00071 −0.00062 | 89.45 +0.05 −0.06 | 0.846 +0.026 −0.030 | 88.62 +6.05 −6.43 | 6.236 +0.239 −0.205 | 422 +30 −25 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.8 yr; T0 2455738.040643 ± 0.008230, P 126.55686028 ± 2.4e-3 d; χ²ᵣ 6.365, scatter 40.07 min (median error 14.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -989800 ± 382000 ms/yr (ΔBIC -40.4).

![O − C of Kepler-1936 b](figures/Kepler-1936_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1936 b folded, Kepler](figures/Kepler-1936_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1936 b subtracted; 77,130 points over 1821.75 d, white noise 6691 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.9967 d | 7458 | 3.47 | 9.365 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 99.20779 d | 7005 | 4.46 | 9.301 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 90.94048 d | 7008 | 4.46 | 9.298 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 53.99802 d | 7292 | 3.46 | 9.253 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 72.53608 d | 9315 | 2.46 | 9.229 | 2 | alias (single event: one transit carries 84% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1936 b subtracted; 64,568 points over 1459.45 d, white noise 131.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.734175 d | 11.72 | 13.5 | 8.324 | 788 | threshold |
| 41.99487 d | 61.13 | 8.19 | 6.688 | 31 | alias |
| 3.468527 d | 15.27 | 9.7 | 6.472 | 389 | alias |
| 6.937204 d | 18.61 | 11.3 | 6.002 | 195 | candidate |
| 83.99435 d | 76.55 | 8.07 | 5.839 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

