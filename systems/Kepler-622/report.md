# Kepler-622

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120254625 | 7 | 2 min | 123,049 | 2459391 to 2460533 |
| Kepler | kplr005686174 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-622 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 44.4) | — | 0.02986 +0.00078 −0.00071 | 88.75 +0.13 −0.12 | 0.681 +0.047 −0.050 | 31.21 +1.28 −1.15 | 2.712 +0.093 −0.135 | 892 +47 −42 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455670.83238 ± 0.00244, P 14.2823102 ± 0.0000846 d, 815 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-622 b folded, Kepler](figures/Kepler-622_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-622 b subtracted; 122,508 points over 1142.48 d, white noise 13530 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.92879 d | 14020 | 1.37 | 8.085 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 95.62544 d | 17130 | 0.899 | 8.006 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 84.61008 d | 16690 | 0.975 | 7.934 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 85.83806 d | 15050 | 1.16 | 7.759 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 94.56352 d | 14580 | 0.752 | 7.753 | 3 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-622 b subtracted; 50,017 points over 1426.41 d, white noise 307.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.602912 d | 108.3 | 0.714 | 6.102 | 0 |  (0 transits with data) |
| 19.07046 d | 99.95 | 3.17 | 5.192 | 55 | candidate (one transit deviates (epoch 34, 5.2σ; another planet's transit or a gap's edge?)) |
| 97.29066 d | 226.7 | 3.22 | 5.176 | 11 | candidate |
| 36.05149 d | 210.6 | 1.25 | 5.012 | 17 | candidate (one transit deviates (epoch 18, 4.0σ; another planet's transit or a gap's edge?)) |
| 10.80816 d | 129.1 | 0.948 | 4.843 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

