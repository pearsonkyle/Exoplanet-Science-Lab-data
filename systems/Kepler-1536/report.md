# Kepler-1536

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009280239 | 9 | 29 min | 33,448 | 2454965 to 2456424 |

## Kepler-1536 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 4 | 20.1 | 0.03419 +0.00114 −0.00115 | 89.97 +0.02 −0.03 | 0.133 +0.138 −0.093 | 272.14 +12.18 −11.77 | 10.409 +0.493 −0.436 | 1169 +79 −77 | ok, 4 windows |

**All missions on one line:** 4 times over 3.0 yr; T0 2455333.234071 ± 0.053000, P 364.75954602 ± 4.8e-2 d; χ²ᵣ 119.3, scatter 150.1 min (median error 20.1 min). No flag.

![O − C of Kepler-1536 b](figures/Kepler-1536_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1536 b folded, Kepler](figures/Kepler-1536_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1536 b subtracted; 33,318 points over 1459.45 d, white noise 415.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.9498 d | 939.9 | 0.739 | 6.672 | 0 |  (0 transits with data) |
| 99.16123 d | 752.8 | 2.1 | 6.337 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 70.40255 d | 481.9 | 1.88 | 6.269 | 10 | candidate |
| 14.31786 d | 302.6 | 0.899 | 6.058 | 0 |  (0 transits with data) |
| 6.492842 d | 184.8 | 1 | 5.814 | 4 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

