# Kepler-654

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272843763 | 8 | 30 min, 10 min, 2 min | 78,512 | 2458683 to 2460559 |
| Kepler | kplr009964801 | 14 | 29 min, 59 s | 78,015 | 2454965 to 2456424 |

## Kepler-654 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 32.4) | — | 0.01352 +0.00025 −0.00023 | 89.60 +0.29 −0.43 | 0.113 +0.116 −0.082 | 15.96 +0.23 −0.35 | 6.602 +0.072 −0.084 | 183 +7 −6 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455699.87883 ± 0.00586, P 13.7246610 ± 0.000191 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-654 b folded, Kepler](figures/Kepler-654_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-654 b subtracted; 78,100 points over 1875.84 d, white noise 7562 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.43058 d | 700700 | 0.332 | 99.72 | 0 | residue (0 transits with data) |
| 47.23035 d | 701100 | 0.301 | 99.72 | 0 | residue (0 transits with data) |
| 64.33739 d | 701000 | 0.301 | 99.72 | 0 | residue (0 transits with data) |
| 98.34325 d | 701400 | 0.301 | 99.72 | 0 | residue (0 transits with data) |
| 77.5925 d | 700900 | 0.301 | 99.72 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-654 b subtracted; 77,786 points over 1459.45 d, white noise 155 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.072051 d | 36.57 | 1.71 | 5.426 | 198 | alias |
| 12.13334 d | 55.84 | 1.8 | 5.398 | 80 | candidate |
| 6.394978 d | 41.46 | 1.45 | 4.986 | 145 | alias |
| 11.1806 d | 67.93 | 0.93 | 4.956 | 2 | candidate (one transit deviates (epoch 58, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ) |
| 9.183012 d | 70.74 | 0.68 | 4.942 | 2 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

