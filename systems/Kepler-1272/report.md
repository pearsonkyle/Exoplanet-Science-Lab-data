# Kepler-1272

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399794186 | 3 | 2 min | 50,762 | 2460313 to 2460533 |
| Kepler | kplr003728701 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1272 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 14.9) | — | 0.01894 +0.00071 −0.00069 | 88.86 +0.09 −0.09 | 0.813 +0.026 −0.026 | 41.00 +2.16 −2.13 | 5.835 +0.191 −0.165 | 359 +28 −26 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455686.00471 ± 0.00492, P 51.1319059 ± 0.000597 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1272 b folded, Kepler](figures/Kepler-1272_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1272 b subtracted; 50,452 points over 220.278 d, white noise 12170 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.86082 d | 9762 | 1.45 | 6.47 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 40.40515 d | 9713 | 1.45 | 6.438 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 43.63373 d | 9168 | 1.43 | 6.036 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 5.740503 d | 5018 | 0.738 | 6.017 | 14 | candidate |
| 27.55855 d | 5806 | 2.4 | 5.911 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1272 b subtracted; 64,548 points over 1459.45 d, white noise 275.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.84512 d | 151.6 | 2.77 | 5.768 | 26 | unstable |
| 9.869308 d | 101.8 | 1.22 | 5.755 | 49 | candidate |
| 22.13505 d | 108.8 | 2.14 | 5.519 | 61 | candidate |
| 3.512271 d | 59.71 | 0.983 | 5.14 | 4 | candidate |
| 3.001055 d | 61.05 | 0.763 | 5.079 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

