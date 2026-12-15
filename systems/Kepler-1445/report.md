# Kepler-1445

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351766604 | 8 | 30 min, 10 min, 2 min | 47,350 | 2458683 to 2460506 |
| Kepler | kplr008073705 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1445 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 14.1) | — | 0.00694 +0.00029 −0.00028 | 88.34 +0.48 −0.41 | 0.455 +0.096 −0.125 | 15.70 +0.69 −0.65 | 4.658 +0.134 −0.217 | 48 +4 −4 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455686.81773 ± 0.00388, P 10.6004577 ± 0.000097 d, 46.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1445 b folded, Kepler](figures/Kepler-1445_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1445 b subtracted; 47,065 points over 1822.91 d, white noise 1679 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.90435 d | 2816 | 4.55 | 8.036 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 69.53051 d | 2465 | 5.4 | 7.729 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 98.88606 d | 2187 | 4.97 | 7.303 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 65.42327 d | 1675 | 3.87 | 7.149 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 56.07996 d | 2275 | 3.55 | 7.103 | 2 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1445 b subtracted; 65,018 points over 1470.42 d, white noise 95.15 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.8233 d | 54.88 | 5.78 | 6.544 | 14 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 15, 5.5σ; another planet's transit or a gap's edge?)) |
| 1.657432 d | 18.5 | 0.769 | 5.716 | 0 |  (0 transits with data) |
| 1.722976 d | 10.37 | 2.43 | 5.664 | 787 | candidate |
| 5.955315 d | 14 | 4.33 | 5.643 | 232 | candidate |
| 2.163052 d | 13.09 | 1.9 | 5.582 | 615 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

