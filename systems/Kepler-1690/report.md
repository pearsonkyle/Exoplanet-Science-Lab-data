# Kepler-1690

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006432345 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1690 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 7 | 10.8 | 0.02865 +0.00067 −0.00073 | 89.78 +0.02 −0.02 | 0.724 +0.033 −0.042 | 184.74 +9.69 −8.59 | 7.090 +0.143 −0.136 | 821 +39 −41 | ok, 7 windows |

**All missions on one line:** 7 times over 3.9 yr; T0 2455709.554105 ± 0.004090, P 234.63508830 ± 2.3e-3 d; χ²ᵣ 2.073, scatter 15.99 min (median error 10.8 min). No flag.

![O − C of Kepler-1690 b](figures/Kepler-1690_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1690 b folded, Kepler](figures/Kepler-1690_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1690 b subtracted; 64,562 points over 1459.45 d, white noise 251.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.84308 d | 156.9 | 3.54 | 6.586 | 20 | candidate |
| 17.374 d | 149.8 | 1.03 | 6.457 | 7 | candidate |
| 5.699746 d | 86.18 | 0.952 | 6.263 | 0 |  (0 transits with data) |
| 47.40569 d | 142.1 | 2.89 | 6.255 | 27 | candidate |
| 13.28239 d | 73.41 | 2.99 | 6.251 | 99 | candidate (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

