# Kepler-1636

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009715631 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1636 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 3 | 31.6 | 0.03043 +0.00097 −0.00105 | 89.94 +0.04 −0.05 | 0.183 +0.153 −0.120 | 187.62 +5.85 −7.58 | 17.467 +0.460 −0.463 | 926 +60 −63 | ok, 3 windows |

**All missions on one line:** 3 times over 3.5 yr; T0 2455833.011457 ± 0.009220, P 425.48634652 ± 7.7e-3 d; χ²ᵣ 0.03084, scatter 3.286 min (median error 31.6 min). No flag.

![O − C of Kepler-1636 b](figures/Kepler-1636_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1636 b folded, Kepler](figures/Kepler-1636_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1636 b subtracted; 64,541 points over 1459.45 d, white noise 546.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.53641 d | 356.2 | 3.16 | 5.96 | 17 | candidate |
| 37.47926 d | 355.9 | 1.43 | 5.635 | 27 | candidate |
| 20.98797 d | 256.5 | 1.37 | 5.63 | 48 | candidate |
| 5.344658 d | 147.9 | 1.06 | 5.545 | 36 | candidate |
| 41.97673 d | 271.3 | 2.53 | 5.488 | 30 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

