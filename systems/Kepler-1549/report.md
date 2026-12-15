# Kepler-1549

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003937814 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1549 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 6 | 25.6 | 0.02701 +0.00089 −0.00089 | 89.95 +0.03 −0.05 | 0.147 +0.140 −0.099 | 164.39 +5.18 −4.98 | 10.052 +0.315 −0.281 | 729 +49 −48 | ok, 6 windows |

**All missions on one line:** 6 times over 3.5 yr; T0 2455691.046340 ± 0.008910, P 214.88460716 ± 5.9e-3 d; χ²ᵣ 2.184, scatter 34.05 min (median error 25.6 min). No flag.

![O − C of Kepler-1549 b](figures/Kepler-1549_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1549 b folded, Kepler](figures/Kepler-1549_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1549 b subtracted; 64,579 points over 1459.45 d, white noise 422.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.72893 d | 320.8 | 0.874 | 9.825 | 0 | threshold (0 transits with data) |
| 21.45789 d | 363.9 | 1.02 | 8.592 | 3 | alias |
| 5.364442 d | 195 | 0.757 | 7.83 | 0 | alias (0 transits with data) |
| 8.196167 d | 134.6 | 2.06 | 7.154 | 164 | threshold |
| 32.18687 d | 335.9 | 1.05 | 6.654 | 6 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

