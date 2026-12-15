# Kepler-1453

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158175366 | 2 | 2 min | 29,562 | 2460480 to 2460559 |
| Kepler | kplr010653179 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1453 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 12.4) | — | 0.02443 +0.00108 −0.00107 | 89.29 +0.07 −0.07 | 0.757 +0.035 −0.045 | 61.35 +3.23 −2.95 | 4.050 +0.180 −0.157 | 597 +54 −51 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455690.67425 ± 0.00343, P 47.1610657 ± 0.000384 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1453 b folded, Kepler](figures/Kepler-1453_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1453 b subtracted; 29,400 points over 79.3179 d, white noise 37690 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.85212 d | 24640 | 2.33 | 6.229 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 3.39947 d | 15500 | 0.508 | 5.642 | 13 | candidate |
| 14.83745 d | 17660 | 2.3 | 5.542 | 3 | alias (single event: one transit carries 65% of the SNR²) |
| 6.796918 d | 17700 | 0.703 | 5.523 | 7 | candidate |
| 7.415256 d | 12420 | 2.24 | 5.478 | 6 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1453 b subtracted; 51,325 points over 1459.45 d, white noise 478.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.25343 d | 488.7 | 1.95 | 7.358 | 21 | candidate |
| 97.6424 d | 354.2 | 5.76 | 7.306 | 12 | alias (inconsistent depths: χ²/dof 5.8; odd/even transits offset by 175.5 min (3.6σ): an eccentric eclipsing binary at 195.2848 d?) |
| 32.49941 d | 186.5 | 5.98 | 6.614 | 32 | alias (inconsistent depths: χ²/dof 4.3) |
| 25.05792 d | 248.4 | 2.75 | 6.59 | 42 | candidate (one transit deviates (epoch 35, 4.6σ; another planet's transit or a gap's edge?)) |
| 39.56608 d | 198.8 | 5.88 | 6.506 | 27 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 26, 7.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

