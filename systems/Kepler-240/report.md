# Kepler-240

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005531576 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-240 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 325 | folded (SNR 19.3) | — | 0.01797 +0.00060 −0.00059 | 88.56 +0.80 −0.53 | 0.337 +0.103 −0.181 | 13.32 +0.54 −0.56 | 2.279 +0.057 −0.037 | 323 +22 −21 | ok, 248 windows |

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455694.21952 ± 0.00206, P 4.1445134 ± 0.0000202 d, 283 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-240 b folded, Kepler](figures/Kepler-240_b_kepler_fold.svg)

## Kepler-240 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 166 | folded (SNR 35) | — | 0.02640 +0.00068 −0.00069 | 88.69 +0.30 −0.26 | 0.468 +0.071 −0.093 | 20.48 +0.89 −0.85 | 2.712 +0.063 −0.053 | 697 +36 −36 | ok, 157 windows |

Kepler: too shallow to time transit by transit; all 184 transits folded at one period: T0 2455691.66523 ± 0.0022, P 7.9535377 ± 0.0000415 d, 704 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-240 c folded, Kepler](figures/Kepler-240_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-240 b, Kepler-240 c subtracted; 64,543 points over 1459.41 d, white noise 489.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.27287 d | 347.2 | 4.09 | 6.698 | 15 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 11, 6.2σ; another planet's transit or a gap's edge?)) |
| 75.68243 d | 372.2 | 2.94 | 6.347 | 16 | candidate |
| 2.867337 d | 163.4 | 0.381 | 5.387 | 0 |  (0 transits with data) |
| 0.9328991 d | 76.31 | 0.499 | 5.043 | 0 |  (0 transits with data) |
| 3.916552 d | 127.2 | 0.681 | 4.772 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

