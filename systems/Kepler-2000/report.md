# Kepler-2000

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350814495 | 9 | 10 min, 2 min, 3 min | 72,237 | 2459391 to 2460559 |
| Kepler | kplr011752906 | 27 | 29 min, 59 s | 1,010,515 | 2454965 to 2456415 |

## Kepler-2000 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 59.6) | — | 0.04818 +0.00079 −0.00085 | 88.07 +0.22 −0.20 | 0.703 +0.036 −0.045 | 20.90 +1.12 −1.03 | 1.816 +0.026 −0.025 | 2322 +76 −82 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455686.60314 ± 0.00148, P 6.3831490 ± 0.0000226 d, 2070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-2000 b folded, Kepler](figures/Kepler-2000_b_kepler_fold.svg)

## Kepler-2000 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.84) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 13.1) | — | 0.02395 +0.00097 −0.00103 | 89.51 +0.25 −0.18 | 0.396 +0.113 −0.191 | 46.56 +2.20 −2.66 | 3.195 +0.104 −0.103 | 574 +47 −48 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455679.52953 ± 0.00284, P 20.6180580 ± 0.00014 d, 549 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-2000 c folded, Kepler](figures/Kepler-2000_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-2000 b, Kepler-2000 c subtracted; 71,894 points over 1168.56 d, white noise 16230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.14759 d | 21190 | 1.5 | 7.621 | 3 | candidate |
| 99.78314 d | 22850 | 1.38 | 7.118 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 64.55064 d | 22210 | 1.38 | 7.075 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 87.03964 d | 18780 | 1.5 | 6.943 | 3 | candidate |
| 13.16972 d | 10820 | 0.74 | 6.764 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-2000 b, Kepler-2000 c subtracted; 1,008,196 points over 1450.04 d, white noise 3296 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.687922 d | 103.3 | 3.23 | 5.978 | 249 | alias (one transit deviates (epoch 260, 5.5σ; another planet's transit or a gap's edge?)) |
| 2.250226 d | 143.5 | 1.19 | 5.969 | 352 | candidate |
| 4.32737 d | 219.3 | 0.959 | 5.914 | 159 | candidate |
| 1.732282 d | 142.4 | 0.889 | 5.803 | 396 | candidate |
| 3.975828 d | 199.6 | 0.992 | 5.639 | 173 | alias (one transit deviates (epoch 220, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

