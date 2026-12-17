# Kepler-813

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377782430 | 4 | 2 min | 63,046 | 2460313 to 2460559 |
| Kepler | kplr010964440 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-813 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 26) | — | 0.01955 +0.00068 −0.00079 | 89.02 +0.45 −0.34 | 0.563 +0.115 −0.214 | 32.87 +4.33 −3.46 | 3.771 +0.092 −0.084 | 382 +27 −30 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455699.35589 ± 0.00318, P 19.1295375 ± 0.000144 d, 359 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-813 b folded, Kepler](figures/Kepler-813_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-813 b subtracted; 62,677 points over 246.343 d, white noise 12100 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.62549 d | 4109 | 5.65 | 6.759 | 3 | candidate (single event: one transit carries 70% of the SNR²) |
| 14.34224 d | 6354 | 1.8 | 6.672 | 4 | residue |
| 14.43246 d | 6092 | 1.64 | 5.639 | 3 | alias |
| 38.16412 d | 3639 | 5.78 | 5.624 | 3 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 6, -3.3σ; another planet's transit or a gap's edge?)) |
| 21.69027 d | 2918 | 3.47 | 5.604 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-813 b subtracted; 51,315 points over 1459.45 d, white noise 254.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.914829 d | 66.93 | 0.536 | 5.752 | 0 |  (0 transits with data) |
| 11.06339 d | 139 | 0.672 | 5.703 | 0 |  (0 transits with data) |
| 11.49267 d | 101.8 | 1.4 | 5.695 | 74 | candidate |
| 10.28063 d | 111.2 | 0.933 | 5.454 | 0 |  (0 transits with data) |
| 5.47802 d | 110.2 | 0.489 | 5.26 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

