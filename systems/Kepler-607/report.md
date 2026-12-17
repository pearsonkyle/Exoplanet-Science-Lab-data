# Kepler-607

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159579593 | 8 | 2 min | 145,313 | 2459391 to 2460559 |
| Kepler | kplr008558011 | 8 | 29 min | 31,350 | 2455003 to 2456391 |

## Kepler-607 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 317 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 1005 | folded (SNR 16.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1095 transits folded at one period: T0 2455696.72181 ± 0.0012, P 0.6381631 ± 0.00000191 d, 86.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-607 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 13 | 18.9 | 0.02262 +0.00094 −0.00083 | 89.68 +0.21 −0.16 | 0.314 +0.151 −0.198 | 56.71 +1.89 −2.11 | 5.161 +0.255 −0.269 | 512 +44 −37 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.2 yr; T0 2455567.034424 ± 0.004180, P 39.67716156 ± 4.2e-4 d; χ²ᵣ 1.388, scatter 18.86 min (median error 18.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -28340 ± 92100 ms/yr (ΔBIC 2.434).

![O − C of Kepler-607 c](figures/Kepler-607_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-607 c folded, Kepler](figures/Kepler-607_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-607 b, Kepler-607 c subtracted; 144,709 points over 1168.55 d, white noise 12030 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.60551 d | 5954 | 4.49 | 7.163 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 99.17569 d | 6183 | 4.12 | 7.108 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 66.10716 d | 4672 | 3.48 | 6.998 | 4 | alias (single event: one transit carries 57% of the SNR²) |
| 72.02628 d | 6103 | 4.49 | 6.904 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 57.84195 d | 5664 | 4.49 | 6.721 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-607 b, Kepler-607 c subtracted; 31,248 points over 1388.15 d, white noise 260.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.90344 d | 318.1 | 1.69 | 5.823 | 8 | candidate |
| 74.91798 d | 316.2 | 1.25 | 5.307 | 7 | alias |
| 25.5329 d | 194.8 | 0.963 | 5.009 | 0 |  (0 transits with data) |
| 59.64603 d | 229.6 | 1.93 | 4.984 | 10 | alias |
| 33.09164 d | 182.5 | 1.24 | 4.663 | 13 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

