# Kepler-1405

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184166357 | 2 | 2 min | 36,358 | 2460313 to 2460367 |
| Kepler | kplr004175630 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-1405 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 19.7) | — | 0.02824 +0.00076 −0.00074 | 89.77 +0.16 −0.22 | 0.160 +0.139 −0.108 | 38.86 +1.23 −1.40 | 5.583 +0.161 −0.127 | 798 +44 −41 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455708.40585 ± 0.0049, P 28.2273661 ± 0.000337 d, 771 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1405 b folded, Kepler](figures/Kepler-1405_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1405 b subtracted; 36,176 points over 54.5763 d, white noise 81120 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.72182 d | 41480 | 5.97 | 6.88 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 17.58075 d | 36040 | 5.56 | 6.162 | 3 | alias (single event: one transit carries 80% of the SNR²) |
| 18.57669 d | 24900 | 7.99 | 5.897 | 3 | alias (single event: one transit carries 87% of the SNR²) |
| 19.62603 d | 27470 | 6.87 | 5.825 | 3 | alias (single event: one transit carries 91% of the SNR²) |
| 11.35309 d | 20210 | 7.79 | 5.752 | 5 | alias (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1405 b subtracted; 50,033 points over 1421.19 d, white noise 724.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.12484 d | 448.1 | 5.68 | 6.472 | 12 | candidate |
| 20.06097 d | 294.4 | 2.4 | 5.636 | 52 | candidate |
| 12.50755 d | 276.9 | 1.55 | 5.41 | 83 | candidate |
| 9.906286 d | 160 | 3.53 | 5.243 | 103 | candidate |
| 15.09017 d | 155.3 | 5.57 | 5.242 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

