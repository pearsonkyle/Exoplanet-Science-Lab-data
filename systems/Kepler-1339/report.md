# Kepler-1339

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48354224 | 13 | 30 min, 2 min | 170,157 | 2458683 to 2460559 |
| Kepler | kplr010905911 | 9 | 29 min | 30,541 | 2454965 to 2456424 |

## Kepler-1339 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 224 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 472 | folded (SNR 19.9) | — | 0.00701 +0.00027 −0.00026 | 85.23 +2.18 −1.69 | 0.457 +0.122 −0.196 | 5.47 +0.37 −0.35 | 1.690 +0.071 −0.076 | 49 +4 −4 | ok, 469 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 507 transits folded at one period: T0 2455694.20367 ± 0.00144, P 1.3415544 ± 0.00000458 d, 48.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 2948 m/s, mass < 15.45 M Jup (95%), e held.

![Kepler-1339 b folded, Kepler](figures/Kepler-1339_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1339 b subtracted; 169,369 points over 1875.82 d, white noise 2422 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.65158 d | 1592 | 1.48 | 6.568 | 3 | candidate |
| 58.87246 d | 751.9 | 3.71 | 6.368 | 6 | candidate |
| 64.13872 d | 1514 | 1.16 | 6.272 | 4 | candidate |
| 99.58329 d | 1092 | 2.44 | 5.899 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 91.16519 d | 1135 | 1.74 | 5.807 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1339 b subtracted; 30,431 points over 1459.45 d, white noise 71.33 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.18854 d | 62.03 | 3.83 | 6.245 | 11 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 12, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.1σ (35 and 98 ppm): an eclipsing binary at 104.3771 d?) |
| 96.16972 d | 94.96 | 2.73 | 5.931 | 6 | alias (one transit deviates (epoch 14, 2.8σ; another planet's transit or a gap's edge?)) |
| 53.44804 d | 61.27 | 2.78 | 5.457 | 12 | candidate |
| 20.17835 d | 34.38 | 3.4 | 5.451 | 30 | candidate |
| 63.91866 d | 68.15 | 2.87 | 5.173 | 9 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

