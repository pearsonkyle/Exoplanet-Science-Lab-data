# Kepler-119

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271964647 | 4 | 2 min | 74,625 | 2460313 to 2460559 |
| Kepler | kplr007132798 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-119 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 4.84) | — | — | — | — | — | — | — | not run |
| Kepler | 555 | 553 | 2.89 | 0.04098 +0.00000 −0.00175 | 84.97 +3.07 −0.00 | 0.554 +0.000 −0.305 | 6.32 +0.95 −0.00 | 2.600 +0.000 −0.019 | 1679 +0 −140 | ok, not converged, 553 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.84; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 553 times over 4.0 yr; T0 2455685.299115 ± 0.000091, P 2.42208441 ± 5.2e-7 d; χ²ᵣ 1.101, scatter 3.271 min (median error 2.89 min). No flag.

No period stands out in the O − C.

Period change (not significant): 55.83 ± 87.4 ms/yr (ΔBIC 5.866).

![O − C of Kepler-119 b](figures/Kepler-119_b_oc.svg)

![Kepler-119 b folded, Kepler](figures/Kepler-119_b_kepler_fold.svg)

## Kepler-119 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 329 | folded (SNR 16.9) | — | 0.00942 +0.00046 −0.00035 | 88.01 +1.37 −2.01 | 0.354 +0.256 −0.238 | 10.07 +0.88 −1.39 | 2.904 +0.165 −0.103 | 89 +9 −6 | ok, 321 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455692.65930 ± 0.00247, P 4.1251403 ± 0.0000241 d, 84 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-119 c folded, Kepler](figures/Kepler-119_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-119 b, Kepler-119 c subtracted; 74,307 points over 246.344 d, white noise 14340 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.67389 d | 7492 | 0.744 | 6.397 | 9 | candidate |
| 12.62417 d | 4725 | 1.68 | 5.654 | 8 | candidate |
| 5.901522 d | 4954 | 0.653 | 5.602 | 18 | candidate |
| 2.19109 d | 2993 | 0.601 | 5.189 | 46 | unstable |
| 7.190534 d | 3119 | 1.72 | 5.157 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-119 b, Kepler-119 c subtracted; 64,634 points over 1459.45 d, white noise 192.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.93625 d | 104.7 | 0.728 | 6.577 | 0 |  (0 transits with data) |
| 2.15966 d | 55.04 | 0.355 | 5.285 | 0 |  (0 transits with data) |
| 2.591399 d | 38.78 | 0.783 | 5.132 | 0 |  (0 transits with data) |
| 0.8098193 d | 30.02 | 0.367 | 4.85 | 0 |  (0 transits with data) |
| 1.567069 d | 36.88 | 0.457 | 4.788 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

