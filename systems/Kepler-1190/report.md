# Kepler-1190

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48504464 | 8 | 2 min | 134,901 | 2459391 to 2460559 |
| Kepler | kplr011495458 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1190 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 18.3) | — | 0.01469 +0.00050 −0.00047 | 89.57 +0.29 −0.36 | 0.188 +0.154 −0.126 | 25.12 +0.86 −0.76 | 3.153 +0.093 −0.142 | 216 +15 −14 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455692.28160 ± 0.00256, P 10.4583749 ± 0.0000635 d, 228 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1190 b folded, Kepler](figures/Kepler-1190_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1190 b subtracted; 134,220 points over 1168.55 d, white noise 11520 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.97954 d | 5122 | 4.69 | 6.692 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 91.24806 d | 4902 | 5.11 | 6.613 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 79.06151 d | 5160 | 5.11 | 6.566 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 46.94681 d | 3378 | 5.54 | 6.292 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 82.37285 d | 7190 | 1.41 | 6.05 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1190 b subtracted; 51,324 points over 1459.45 d, white noise 270.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.85172 d | 292 | 1.73 | 6.576 | 14 | candidate |
| 5.27116 d | 124.4 | 0.53 | 5.874 | 0 |  (0 transits with data) |
| 1.741541 d | 75.39 | 0.468 | 5.828 | 0 |  (0 transits with data) |
| 7.910865 d | 95.26 | 1.22 | 5.684 | 67 | alias |
| 1.181159 d | 66.96 | 0.38 | 5.665 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

