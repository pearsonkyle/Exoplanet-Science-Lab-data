# Kepler-869

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299218299 | 4 | 2 min | 63,568 | 2460480 to 2460584 |
| Kepler | kplr012254792 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-869 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | 34 | 20.4 | 0.02751 +0.00056 −0.00058 | 89.80 +0.14 −0.17 | 0.163 +0.138 −0.113 | 47.43 +1.17 −1.42 | 6.561 +0.141 −0.126 | 757 +31 −32 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.9 yr; T0 2455659.794646 ± 0.002730, P 40.42871179 ± 2.6e-4 d; χ²ᵣ 1.415, scatter 26.37 min (median error 20.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2813 ± 44700 ms/yr (ΔBIC 3.521).

![O − C of Kepler-869 b](figures/Kepler-869_b_oc.svg)

**Velocities:** no velocities.

![Kepler-869 b folded, Kepler](figures/Kepler-869_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-869 b subtracted; 63,215 points over 104.447 d, white noise 20370 ppm; periods 0.5 to 52.223 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.63738 d | 20210 | 0.513 | 6.792 | 4 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?)) |
| 9.562294 d | 7846 | 0.937 | 5.499 | 10 | alias (single event: one transit carries 60% of the SNR²) |
| 19.20245 d | 9854 | 1.14 | 5.459 | 5 | candidate |
| 0.6600849 d | 3951 | 0.27 | 5.418 | 132 | candidate |
| 21.20475 d | 7522 | 1.84 | 5.345 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-869 b subtracted; 64,578 points over 1459.45 d, white noise 397.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.71439 d | 185.3 | 0.961 | 5.67 | 0 |  (0 transits with data) |
| 11.40396 d | 130.9 | 1.54 | 5.616 | 115 | candidate |
| 22.17543 d | 182.6 | 1.44 | 5.505 | 56 | candidate |
| 8.482906 d | 96.59 | 1.93 | 5.332 | 157 | candidate |
| 5.285711 d | 73.83 | 2.03 | 5.289 | 250 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

