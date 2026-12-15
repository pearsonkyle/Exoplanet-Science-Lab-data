# Kepler-1840

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006149910 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1840 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 10 | 21.1 | 0.02769 +0.00085 −0.00097 | 89.77 +0.06 −0.05 | 0.501 +0.083 −0.125 | 126.08 +7.78 −7.19 | 7.149 +0.179 −0.173 | 767 +48 −53 | ok, 10 windows |

**All missions on one line:** 10 times over 3.2 yr; T0 2455398.960182 ± 0.006620, P 131.18945533 ± 2.4e-3 d; χ²ᵣ 3.428, scatter 35.49 min (median error 21.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 120600 ± 423000 ms/yr (ΔBIC 2.024).

![O − C of Kepler-1840 b](figures/Kepler-1840_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1840 b folded, Kepler](figures/Kepler-1840_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1840 b subtracted; 64,575 points over 1459.45 d, white noise 379 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.630141 d | 240.9 | 0.471 | 6.759 | 0 |  (0 transits with data) |
| 58.38422 d | 264 | 2.03 | 5.937 | 22 | candidate |
| 5.487724 d | 134.6 | 0.701 | 5.878 | 0 |  (0 transits with data) |
| 87.02793 d | 306.8 | 2.27 | 5.819 | 14 | alias |
| 22.84556 d | 201.6 | 1.23 | 5.74 | 27 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

