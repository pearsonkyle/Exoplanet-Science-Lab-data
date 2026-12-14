# Kepler-1221

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279912260 | 2 | 2 min | 29,570 | 2460480 to 2460559 |
| Kepler | kplr009269042 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1221 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 17.5) | — | 0.01863 +0.00067 −0.00065 | 89.07 +0.41 −0.28 | 0.426 +0.098 −0.178 | 26.14 +1.50 −1.34 | 3.235 +0.077 −0.047 | 347 +25 −24 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455695.09624 ± 0.0028, P 12.0009479 ± 0.0000798 d, 319 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1221 b folded, Kepler](figures/Kepler-1221_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1221 b subtracted; 29,407 points over 79.3177 d, white noise 30220 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.39184 d | 18250 | 2.29 | 5.945 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 26.09035 d | 17270 | 2.52 | 5.937 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 12.81491 d | 13110 | 2.87 | 5.806 | 3 | unstable (single event: one transit carries 70% of the SNR²) |
| 13.61385 d | 12510 | 2.7 | 5.453 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 10.43577 d | 9093 | 2.85 | 5.209 | 5 | alias (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1221 b subtracted; 64,541 points over 1459.45 d, white noise 424.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.103852 d | 180.1 | 0.478 | 5.891 | 0 |  (0 transits with data) |
| 2.607959 d | 116.8 | 0.579 | 5.884 | 0 |  (0 transits with data) |
| 4.529502 d | 142.9 | 0.646 | 5.7 | 0 |  (0 transits with data) |
| 3.439847 d | 147.7 | 0.448 | 5.648 | 0 |  (0 transits with data) |
| 5.324304 d | 133.9 | 0.803 | 5.632 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

