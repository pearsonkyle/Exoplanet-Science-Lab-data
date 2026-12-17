# Kepler-262

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122673489 | 5 | 2 min | 90,785 | 2459391 to 2460533 |
| Kepler | kplr001718189 | 16 | 29 min, 59 s | 92,577 | 2454965 to 2456415 |

## Kepler-262 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 14.4) | — | 0.01394 +0.00050 −0.00055 | 88.80 +0.20 −0.17 | 0.566 +0.056 −0.080 | 26.82 +1.08 −1.06 | 3.136 +0.111 −0.092 | 194 +14 −15 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455688.97592 ± 0.00255, P 13.0605931 ± 0.0000797 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-262 b folded, Kepler](figures/Kepler-262_b_kepler_fold.svg)

## Kepler-262 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 18.6) | — | 0.01808 +0.00064 −0.00063 | 88.98 +0.11 −0.10 | 0.673 +0.045 −0.056 | 37.52 +1.64 −1.45 | 3.394 +0.164 −0.137 | 327 +24 −23 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 63 transits folded at one period: T0 2455698.49061 ± 0.00286, P 21.8536179 ± 0.000149 d, 291 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-262 c folded, Kepler](figures/Kepler-262_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-262 b, Kepler-262 c subtracted; 90,233 points over 1142.48 d, white noise 40450 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.72592 d | 33670 | 4.16 | 7.45 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 61.57431 d | 33550 | 4.16 | 7.425 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 54.33027 d | 33430 | 4.16 | 7.401 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 76.96643 d | 33400 | 4.16 | 7.394 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 83.9621 d | 33720 | 4.1 | 7.394 | 2 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-262 b, Kepler-262 c subtracted; 92,270 points over 1450.04 d, white noise 269.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.72564 d | 171.7 | 4.47 | 6.349 | 14 | candidate |
| 16.45881 d | 127.7 | 1.09 | 5.611 | 34 | alias |
| 2.141145 d | 81.9 | 0.357 | 5.61 | 11 | candidate |
| 7.585906 d | 99.47 | 0.84 | 5.552 | 3 | candidate |
| 1.225409 d | 52.19 | 0.454 | 5.302 | 18 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

