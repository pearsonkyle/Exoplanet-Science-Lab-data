# Kepler-1563

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299028607 | 16 | 30 min, 10 min, 3 min, 2 min | 155,440 | 2458683 to 2460584 |
| Kepler | kplr012505503 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1563 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 115 | not recovered (fold SNR 4.51) | — | — | — | — | — | — | — | not run |
| Kepler | 399 | folded (SNR 13.4) | — | 0.00724 +0.00026 −0.00026 | 89.10 +0.63 −0.97 | 0.112 +0.115 −0.077 | 7.02 +0.52 −0.28 | 3.741 +0.142 −0.278 | 52 +4 −4 | ok, 393 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 422 transits folded at one period: T0 2455690.22782 ± 0.00351, P 3.4327221 ± 0.0000284 d, 48 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1563 b folded, Kepler](figures/Kepler-1563_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1563 b subtracted; 154,527 points over 1900.97 d, white noise 5983 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.85193 d | 53020 | 0.415 | 30.88 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 60.0σ; another planet's transit or a gap's edge?)) |
| 84.30563 d | 49640 | 0.396 | 29.35 | 1 |  (1 transit with data; odd/even depths differ by 71.5σ (-427 and 335637 ppm): an eclipsing binary at 168.6113 d?) |
| 71.60137 d | 45690 | 0.375 | 29.16 | 2 | residue |
| 80.14967 d | 51000 | 0.389 | 28.36 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 56.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.4σ) |
| 88.18334 d | 42710 | 0.402 | 28.08 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 66.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.4σ; odd/even depths differ by 48.0σ (2699 and 174177 ppm): an eclipsing binary at 176.3667 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1563 b subtracted; 65,081 points over 1470.42 d, white noise 179.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.37686 d | 145 | 3.31 | 6.957 | 15 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 13, 10.0σ; another planet's transit or a gap's edge?)) |
| 82.37753 d | 125.9 | 3.37 | 6.404 | 16 | residue |
| 9.989254 d | 48.81 | 2.38 | 5.925 | 135 | candidate |
| 3.085165 d | 37.17 | 1.12 | 5.472 | 115 | candidate |
| 2.910068 d | 43.35 | 0.758 | 5.408 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

