# Kepler-833

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159397031 | 3 | 2 min | 47,929 | 2460480 to 2460559 |
| Kepler | kplr009214942 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-833 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 29.5) | — | 0.02933 +0.00062 −0.00064 | 89.05 +0.11 −0.09 | 0.628 +0.038 −0.046 | 37.84 +1.52 −1.42 | 3.090 +0.056 −0.051 | 860 +36 −37 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455687.39384 ± 0.0026, P 18.7546573 ± 0.000116 d, 774 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-833 b folded, Kepler](figures/Kepler-833_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-833 b subtracted; 47,660 points over 79.3181 d, white noise 27100 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.38385 d | 23130 | 0.724 | 5.708 | 3 | unstable |
| 14.8693 d | 13510 | 1.07 | 5.132 | 5 | candidate |
| 2.2644 d | 8560 | 0.365 | 4.969 | 32 | candidate |
| 1.434692 d | 5738 | 0.517 | 4.943 | 49 | candidate |
| 1.516585 d | 3521 | 1.63 | 4.925 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-833 b subtracted; 64,583 points over 1459.45 d, white noise 473.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.05047 d | 481 | 1.86 | 7.029 | 17 | candidate (inconsistent depths: χ²/dof 4.4) |
| 18.42559 d | 183.5 | 2.71 | 6.603 | 70 | residue (inconsistent depths: χ²/dof 2.2) |
| 9.072156 d | 239.8 | 0.681 | 6.214 | 0 |  (0 transits with data) |
| 2.45359 d | 113.5 | 0.693 | 5.773 | 0 |  (0 transits with data) |
| 12.81096 d | 234.2 | 0.831 | 5.743 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

