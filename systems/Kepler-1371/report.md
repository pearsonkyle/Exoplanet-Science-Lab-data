# Kepler-1371

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158840095 | 12 | 30 min, 2 min | 166,581 | 2458683 to 2460559 |
| Kepler | kplr010397751 | 16 | 29 min, 59 s | 92,575 | 2454965 to 2456415 |

## Kepler-1371 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 363 | folded (SNR 13.7) | — | 0.07124 +0.05420 −0.04040 | 84.23 +0.54 −2.39 | 1.084 +0.484 −0.067 | 10.97 +0.87 −0.75 | 0.432 +0.096 −0.432 | 5075 +10660 −4124 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 392 transits folded at one period: T0 2455688.93357 ± 0.00208, P 3.4462218 ± 0.0000172 d, 62.9 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1371 b folded, Kepler](figures/Kepler-1371_b_kepler_fold.svg)

## Kepler-1371 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 139 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 629 | folded (SNR 11.2) | — | 0.01134 +0.00440 −0.00472 | 83.29 +1.90 −3.09 | 0.899 +0.399 −0.245 | 7.73 +0.63 −0.55 | 0.934 +0.594 −0.934 | 129 +119 −85 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 670 transits folded at one period: T0 2455690.19982 ± 0.00179, P 2.0054240 ± 0.00000859 d, 44.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1371 c folded, Kepler](figures/Kepler-1371_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1371 b, Kepler-1371 c subtracted; 165,803 points over 1875.84 d, white noise 7943 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.39559 d | 2798 | 4.73 | 7.404 | 5 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (2002 and 4678 ppm): an eclipsing binary at 168.7912 d?) |
| 87.32185 d | 5831 | 1.73 | 7.325 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 92.96561 d | 5045 | 5.21 | 7.25 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 91.6038 d | 4802 | 5.19 | 7.114 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 81.52394 d | 6488 | 3.13 | 6.815 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1371 b, Kepler-1371 c subtracted; 92,280 points over 1450.04 d, white noise 168.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Listed: 2.905132 d (42.88 ppm, SNR 10.12, 431 transits); 5.431078 d (57.48 ppm, SNR 9.711, 230 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.905132 d | 42.88 | 2.45 | 10.12 | 431 | threshold (inconsistent depths: χ²/dof 1.4) |
| 5.431078 d | 57.48 | 2.36 | 9.711 | 230 | threshold |
| 4.288864 d | 46.22 | 2.37 | 8.77 | 291 | threshold |
| 10.86178 d | 76.51 | 1.9 | 8.138 | 116 | alias |
| 5.810237 d | 51.15 | 2.23 | 8.028 | 213 | alias (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

