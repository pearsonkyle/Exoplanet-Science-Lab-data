# Kepler-1304

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399819857 | 2 | 2 min | 34,405 | 2460480 to 2460533 |
| Kepler | kplr004346178 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1304 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 13.7) | — | 0.01985 +0.00133 −0.00117 | 84.28 +0.36 −0.36 | 0.951 +0.007 −0.009 | 9.54 +0.56 −0.52 | 4.787 +0.230 −0.195 | 394 +54 −45 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455686.42505 ± 0.00354, P 16.1287002 ± 0.000142 d, 232 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1304 b folded, Kepler](figures/Kepler-1304_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1304 b subtracted; 34,194 points over 53.2487 d, white noise 21840 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.73726 d | 6073 | 5.46 | 6.538 | 6 | candidate |
| 14.71399 d | 8662 | 2.76 | 6.209 | 4 | unstable |
| 22.42472 d | 10800 | 2.19 | 5.984 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 7.805919 d | 6204 | 2.87 | 5.972 | 7 | candidate |
| 11.64226 d | 16800 | 0.955 | 5.955 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1304 b subtracted; 64,501 points over 1459.45 d, white noise 396.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.2369 d | 175.9 | 7.16 | 9.731 | 43 | residue (inconsistent depths: χ²/dof 5.7) |
| 64.46551 d | 271.6 | 4.52 | 8.439 | 21 | residue (inconsistent depths: χ²/dof 4.8) |
| 96.81237 d | 268.2 | 5.62 | 7.911 | 15 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 9.0) |
| 16.13574 d | 86.12 | 6.54 | 6.352 | 85 | residue (inconsistent depths: χ²/dof 6.4) |
| 7.693153 d | 165.9 | 0.832 | 6.203 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

