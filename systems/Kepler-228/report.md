# Kepler-228

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010872983 | 20 | 29 min, 59 s | 525,951 | 2455003 to 2456424 |

## Kepler-228 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 377 | folded (SNR 13.2) | — | 0.01362 +0.00090 −0.00088 | 86.83 +1.68 −1.32 | 0.407 +0.138 −0.209 | 7.30 +0.39 −0.40 | 2.499 +0.117 −0.139 | 185 +25 −23 | ok, 154 windows |

Kepler: too shallow to time transit by transit; all 402 transits folded at one period: T0 2455713.22854 ± 0.00228, P 2.5665636 ± 0.0000142 d, 181 ppm in the fold.

Kepler fit: 154 of 308 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-228 b folded, Kepler](figures/Kepler-228_b_kepler_fold.svg)

## Kepler-228 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 232 | folded (SNR 35.1) | — | 0.02317 +0.00061 −0.00055 | 88.83 +0.79 −0.99 | 0.202 +0.153 −0.135 | 9.76 +0.29 −0.38 | 3.234 +0.069 −0.076 | 537 +29 −25 | ok, 115 windows |

Kepler: too shallow to time transit by transit; all 251 transits folded at one period: T0 2455712.96699 ± 0.00258, P 4.1344349 ± 0.000026 d, 579 ppm in the fold.

Kepler fit: 115 of 230 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-228 c folded, Kepler](figures/Kepler-228_c_kepler_fold.svg)

## Kepler-228 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 86 | 73 | 12.3 | 0.03645 +0.00051 −0.00050 | 89.39 +0.41 −0.45 | 0.205 +0.137 −0.135 | 19.02 +0.39 −0.76 | 4.525 +0.043 −0.039 | 1329 +37 −36 | ok, 73 windows |

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 73 times over 3.8 yr; T0 2455658.765384 ± 0.000858, P 11.09431111 ± 2.7e-5 d; χ²ᵣ 0.9195, scatter 13.48 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5296 ± 4250 ms/yr (ΔBIC 2.735).

![O − C of Kepler-228 d](figures/Kepler-228_d_oc.svg)

**Velocities:** no velocities.

![Kepler-228 d folded, Kepler](figures/Kepler-228_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-228 b, Kepler-228 c, Kepler-228 d subtracted; 524,684 points over 1421.2 d, white noise 577.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.07988 d | 425 | 2.19 | 4.655 | 10 | candidate |
| 26.15228 d | 279.2 | 1.26 | 4.596 | 28 | candidate |
| 21.94432 d | 315.1 | 0.831 | 4.497 | 16 | alias |
| 33.1887 d | 245.6 | 2.07 | 4.471 | 29 | alias |
| 53.39364 d | 270.5 | 2.04 | 3.909 | 19 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

