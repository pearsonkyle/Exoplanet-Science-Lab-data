# Kepler-1882

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159449495 | 11 | 30 min, 10 min, 2 min | 104,057 | 2458683 to 2460559 |
| Kepler | kplr007749773 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1882 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | folded (SNR 17.7) | — | 0.00770 +0.00041 −0.00033 | 88.52 +0.98 −1.19 | 0.448 +0.229 −0.284 | 17.40 +1.74 −2.91 | 5.442 +0.160 −0.159 | 59 +6 −5 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455694.71189 ± 0.00486, P 13.7872435 ± 0.000158 d, 54.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1882 b folded, Kepler](figures/Kepler-1882_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1882 b subtracted; 103,494 points over 1875.84 d, white noise 5963 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.5429 d | 37160 | 2.84 | 16.86 | 2 | threshold (single event: one transit carries 74% of the SNR²) |
| 83.73255 d | 24250 | 4.7 | 13.98 | 2 | threshold (single event: one transit carries 90% of the SNR²) |
| 74.08303 d | 22010 | 4.7 | 12.97 | 2 | threshold (single event: one transit carries 67% of the SNR²) |
| 99.30422 d | 12510 | 5.11 | 10.88 | 3 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 7, -7.0σ; another planet's transit or a gap's edge?)) |
| 69.09835 d | 16970 | 2.59 | 10.65 | 4 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 38.8) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1882 b subtracted; 65,042 points over 1470.42 d, white noise 80 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.95989 d | 33.21 | 4.28 | 7.269 | 60 | threshold (one transit deviates (epoch 23, -5.3σ; another planet's transit or a gap's edge?)) |
| 43.91941 d | 54.3 | 2.7 | 6.827 | 32 | alias |
| 7.513893 d | 25.41 | 1.5 | 5.802 | 173 | candidate |
| 1.701174 d | 7.065 | 4.43 | 5.766 | 795 | alias (inconsistent depths: χ²/dof 1.4) |
| 8.829353 d | 19.55 | 2.91 | 5.713 | 155 | candidate (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

