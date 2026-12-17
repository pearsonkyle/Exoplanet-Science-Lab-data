# Kepler-1527

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009480535 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1527 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 14.1 | 0.03133 +0.00072 −0.00076 | 89.87 +0.09 −0.10 | 0.216 +0.153 −0.150 | 93.41 +2.85 −4.14 | 13.138 +0.296 −0.264 | 982 +46 −47 | ok, 5 windows |

**All missions on one line:** 5 times over 3.1 yr; T0 2455516.867649 ± 0.004350, P 160.13120308 ± 1.8e-3 d; χ²ᵣ 0.5758, scatter 8.283 min (median error 14.1 min). No flag.

![O − C of Kepler-1527 b](figures/Kepler-1527_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1527 b folded, Kepler](figures/Kepler-1527_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1527 b subtracted; 51,531 points over 1459.45 d, white noise 366.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.16908 d | 272.8 | 2.29 | 6.212 | 19 | candidate |
| 98.61077 d | 223.7 | 4.47 | 5.178 | 10 | candidate (single event: one transit carries 52% of the SNR²) |
| 4.44721 d | 102.2 | 0.853 | 5.069 | 0 |  (0 transits with data) |
| 17.60936 d | 132.7 | 1.87 | 4.873 | 59 | candidate |
| 75.21766 d | 192.8 | 4.43 | 4.801 | 12 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

