# Kepler-1473

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290034635 | 11 | 30 min, 10 min, 2 min | 97,777 | 2458683 to 2460559 |
| Kepler | kplr011241912 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1473 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 17.5) | — | 0.00983 +0.00038 −0.00038 | 88.63 +0.33 −0.25 | 0.540 +0.083 −0.120 | 22.52 +1.02 −0.86 | 4.164 +0.249 −0.223 | 97 +8 −7 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 101 transits folded at one period: T0 2455693.20555 ± 0.00321, P 14.4274108 ± 0.00011 d, 93.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1473 b folded, Kepler](figures/Kepler-1473_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1473 b subtracted; 97,223 points over 1875.84 d, white noise 15590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.16312 d | 48480 | 4.89 | 11.63 | 3 | alias |
| 90.74773 d | 71560 | 3.79 | 11.6 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 81.70564 d | 51130 | 4.15 | 11.15 | 3 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 22, -3.3σ; another planet's transit or a gap's edge?)) |
| 86.5462 d | 62890 | 3.5 | 11 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 74.31396 d | 32190 | 4.89 | 10.74 | 4 | alias (one transit deviates (epoch 24, -4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1473 b subtracted; 64,578 points over 1459.45 d, white noise 121.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.05569 d | 27.94 | 5.04 | 5.628 | 76 | candidate |
| 8.249829 d | 29.33 | 2.11 | 5.597 | 164 | candidate |
| 1.228295 d | 25.79 | 0.405 | 5.538 | 0 |  (0 transits with data) |
| 10.20994 d | 39.01 | 1.39 | 5.405 | 105 | alias |
| 6.068703 d | 22.39 | 2.36 | 5.227 | 222 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

