# Kepler-1784

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273690421 | 2 | 2 min | 35,411 | 2460507 to 2460559 |
| Kepler | kplr008578780 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1784 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 22.8) | — | 0.02235 +0.00080 −0.00086 | 88.91 +0.38 −0.31 | 0.474 +0.102 −0.148 | 24.68 +1.27 −1.42 | 3.823 +0.154 −0.158 | 499 +36 −38 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455699.95943 ± 0.00312, P 13.5905118 ± 0.000101 d, 490 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1784 b folded, Kepler](figures/Kepler-1784_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1784 b subtracted; 35,249 points over 52.6541 d, white noise 41130 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.2. Listed: 20.69599 d (42370 ppm, SNR 9.302, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.69599 d | 42370 | 5.49 | 9.302 | 2 | threshold (single event: one transit carries 74% of the SNR²) |
| 13.21932 d | 12580 | 5.35 | 6.75 | 4 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 4.11808 d | 16110 | 0.685 | 5.458 | 12 | candidate |
| 11.40732 d | 7270 | 7.51 | 5.439 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 6.2σ; another planet's transit or a gap's edge?)) |
| 4.89167 d | 11220 | 1.7 | 5.425 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1784 b subtracted; 64,576 points over 1459.45 d, white noise 439.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.17702 d | 87.13 | 6.45 | 5.932 | 96 | unstable |
| 9.064208 d | 141.5 | 1.79 | 5.809 | 146 | residue |
| 7.148109 d | 173.3 | 0.877 | 5.691 | 0 |  (0 transits with data) |
| 10.56299 d | 160.9 | 1.46 | 5.489 | 121 | candidate |
| 1.112893 d | 59.09 | 1.04 | 5.368 | 137 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

