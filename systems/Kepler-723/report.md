# Kepler-723

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164786087 | 9 | 2 min | 157,850 | 2459391 to 2460559 |
| Kepler | kplr008544996 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-723 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 33.8) | — | 0.12084 +0.00247 −0.00252 | 88.91 +0.77 −0.99 | 0.201 +0.162 −0.143 | 10.61 +0.29 −0.50 | 3.238 +0.064 −0.061 | 14601 +603 −604 | ok, 53 windows |
| Kepler | 329 | 329 | 0.614 | 0.12300 +0.00065 −0.00061 | 88.12 +0.22 −0.22 | 0.336 +0.034 −0.036 | 10.22 +0.11 −0.11 | 3.276 +0.007 −0.007 | 15130 +160 −149 | ok, 329 windows |

TESS: too shallow to time transit by transit; all 64 transits folded at one period: T0 2459974.84981 ± 0.00259, P 4.0822615 ± 0.0000313 d, 14100 ppm in the fold.

**All missions on one line:** 329 times over 4.0 yr; T0 2455704.788841 ± 0.000027, P 4.08227513 ± 2.6e-7 d; χ²ᵣ 1.252, scatter 0.7822 min (median error 0.614 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2.326 ± 44.1 ms/yr (ΔBIC 5.793).

![O − C of Kepler-723 b](figures/Kepler-723_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 353 times over 15.3 yr (Kepler 329, TESS 24): dP/dt -16.84 ± 16.7 ms/yr (ΔBIC 4.847). No flag.

![All published times of Kepler-723 b](figures/Kepler-723_b_baseline.svg)

![Kepler-723 b folded, TESS](figures/Kepler-723_b_tess_fold.svg)

![Kepler-723 b folded, Kepler](figures/Kepler-723_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-723 b subtracted; 157,245 points over 1168.55 d, white noise 24080 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.20866 d | 5213 | 2.24 | 5.942 | 14 | candidate |
| 44.05555 d | 7256 | 2.57 | 5.726 | 6 | candidate |
| 85.97944 d | 9411 | 2.16 | 5.633 | 4 | candidate |
| 16.11644 d | 5662 | 1.81 | 5.409 | 13 | candidate |
| 6.964672 d | 3773 | 1.72 | 5.406 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-723 b subtracted; 64,668 points over 1459.45 d, white noise 351.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.97649 d | 315.8 | 2.31 | 6.654 | 15 | candidate |
| 5.792183 d | 121.1 | 0.807 | 5.942 | 0 |  (0 transits with data) |
| 2.630567 d | 82.5 | 0.624 | 5.255 | 0 |  (0 transits with data) |
| 1.199578 d | 80.55 | 0.286 | 5.17 | 0 |  (0 transits with data) |
| 1.482896 d | 56.28 | 0.633 | 4.817 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

