# Kepler-1545

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010360722 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-1545 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 12 | 0.03258 +0.00107 −0.00099 | 89.72 +0.03 −0.03 | 0.677 +0.038 −0.044 | 139.65 +5.66 −5.84 | 6.982 +0.189 −0.164 | 1061 +71 −64 | ok, 6 windows |

**All missions on one line:** 6 times over 3.6 yr; T0 2455726.538200 ± 0.003470, P 163.69188870 ± 1.4e-3 d; χ²ᵣ 0.3788, scatter 7.648 min (median error 12 min). No flag.

![O − C of Kepler-1545 b](figures/Kepler-1545_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1545 b folded, Kepler](figures/Kepler-1545_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1545 b subtracted; 51,564 points over 1459.45 d, white noise 436.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.45756 d | 256.1 | 3.55 | 5.651 | 17 | alias |
| 96.33444 d | 361.7 | 2.35 | 5.403 | 12 | candidate |
| 99.50756 d | 450.7 | 1.49 | 5.326 | 11 | candidate |
| 6.349753 d | 199.9 | 0.443 | 4.902 | 0 |  (0 transits with data) |
| 17.39502 d | 198.9 | 1.18 | 4.902 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

