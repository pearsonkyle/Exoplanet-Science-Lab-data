# Kepler-872

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271669275 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007901948 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-872 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 525 | folded (SNR 35.8) | — | 0.01651 +0.00037 −0.00032 | 89.31 +0.47 −0.67 | 0.106 +0.098 −0.073 | 8.75 +0.16 −0.22 | 2.272 +0.048 −0.033 | 273 +12 −11 | ok, 350 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 558 transits folded at one period: T0 2455693.45898 ± 0.00207, P 2.5788551 ± 0.0000127 d, 281 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-872 b folded, Kepler](figures/Kepler-872_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-872 b subtracted; 36,401 points over 52.654 d, white noise 29850 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7935169 d | 9620 | 0.26 | 6.367 | 64 | candidate |
| 12.64892 d | 15860 | 1.22 | 5.68 | 4 | candidate |
| 19.40933 d | 11620 | 2.82 | 5.471 | 3 | candidate |
| 2.133084 d | 10470 | 0.401 | 5.261 | 24 | candidate |
| 1.245745 d | 6902 | 0.522 | 5.112 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-872 b subtracted; 64,599 points over 1459.45 d, white noise 345.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.78945 d | 267.2 | 2.18 | 6.835 | 24 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 21, 9.4σ; another planet's transit or a gap's edge?)) |
| 61.28574 d | 168.9 | 4.91 | 6.116 | 20 | candidate (inconsistent depths: χ²/dof 4.0) |
| 1.204503 d | 86.91 | 0.275 | 5.472 | 0 |  (0 transits with data) |
| 2.289374 d | 74.53 | 0.636 | 5.222 | 0 |  (0 transits with data) |
| 1.228217 d | 41.5 | 0.961 | 4.854 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

