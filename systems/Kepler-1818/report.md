# Kepler-1818

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120251654 | 3 | 2 min | 50,547 | 2460313 to 2460533 |
| Kepler | kplr005342473 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1818 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 16.4) | — | 0.01122 +0.00035 −0.00040 | 87.64 +1.24 −0.93 | 0.408 +0.120 −0.203 | 9.80 +0.58 −0.61 | 3.350 +0.097 −0.072 | 126 +8 −9 | ok, 224 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 244 transits folded at one period: T0 2455679.69744 ± 0.00299, P 4.6449507 ± 0.0000338 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1818 b folded, Kepler](figures/Kepler-1818_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1818 b subtracted; 50,239 points over 220.278 d, white noise 12020 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.20541 d | 11780 | 1.16 | 7.387 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 22.09741 d | 9272 | 1.69 | 6.86 | 3 | candidate (single event: one transit carries 79% of the SNR²) |
| 16.8831 d | 5361 | 1.6 | 6.108 | 5 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 10, 3.4σ; another planet's transit or a gap's edge?)) |
| 9.445532 d | 3423 | 2.35 | 5.604 | 8 | candidate (single event: one transit carries 65% of the SNR²) |
| 20.42795 d | 3867 | 3.02 | 5.362 | 4 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 8, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1818 b subtracted; 50,018 points over 1426.41 d, white noise 246.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.98223 d | 272.6 | 1.33 | 6.042 | 8 | candidate |
| 37.23181 d | 153.7 | 1.85 | 5.788 | 27 | candidate |
| 9.684388 d | 86.86 | 1.45 | 5.631 | 102 | candidate |
| 89.61102 d | 295.1 | 1.25 | 5.596 | 6 | candidate (single event: one transit carries 54% of the SNR²) |
| 0.7831517 d | 35.93 | 0.686 | 5.57 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

