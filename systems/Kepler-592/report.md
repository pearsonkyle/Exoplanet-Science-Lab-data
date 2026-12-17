# Kepler-592

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377782184 | 2 | 2 min | 29,358 | 2460480 to 2460559 |
| Kepler | kplr011073351 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-592 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 380 | folded (SNR 57.6) | — | 0.01976 +0.00043 −0.00044 | 86.09 +0.88 −0.80 | 0.502 +0.071 −0.094 | 7.35 +0.38 −0.36 | 2.613 +0.030 −0.028 | 390 +17 −17 | ok, 360 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 403 transits folded at one period: T0 2455694.73587 ± 0.00223, P 2.8201937 ± 0.0000149 d, 400 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-592 b folded, Kepler](figures/Kepler-592_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-592 b subtracted; 29,195 points over 79.3179 d, white noise 15650 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.45441 d | 11890 | 0.733 | 6.314 | 4 | candidate (single event: one transit carries 65% of the SNR²) |
| 13.33894 d | 10240 | 1.02 | 5.469 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.482593 d | 5817 | 0.344 | 5.431 | 26 | candidate |
| 1.218646 d | 3785 | 0.643 | 5.28 | 31 | candidate |
| 2.669592 d | 4875 | 0.764 | 5.135 | 15 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-592 b subtracted; 51,326 points over 1459.45 d, white noise 273.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.57223 d | 271.8 | 2.63 | 6.754 | 11 | candidate |
| 2.841745 d | 64.17 | 1.13 | 6.157 | 109 | residue |
| 4.448621 d | 85.85 | 0.832 | 5.624 | 0 |  (0 transits with data) |
| 1.271917 d | 63.4 | 0.419 | 5.523 | 0 |  (0 transits with data) |
| 2.017441 d | 66.62 | 0.551 | 5.28 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

