# Kepler-943

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120106432 | 3 | 2 min | 49,032 | 2460313 to 2460533 |
| Kepler | kplr006185331 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-943 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 6.29 | 0.05734 +0.00082 −0.00093 | 88.89 +0.17 −0.16 | 0.628 +0.049 −0.067 | 32.47 +1.95 −1.79 | 9.962 +0.120 −0.111 | 3287 +95 −105 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455739.537874 ± 0.001090, P 49.77009104 ± 1.3e-4 d; χ²ᵣ 1.23, scatter 6.292 min (median error 6.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13410 ± 22400 ms/yr (ΔBIC 2.553).

![O − C of Kepler-943 b](figures/Kepler-943_b_oc.svg)

**Velocities:** no velocities.

![Kepler-943 b folded, Kepler](figures/Kepler-943_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-943 b subtracted; 48,656 points over 220.278 d, white noise 38230 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.57434 d | 13240 | 4.77 | 6.996 | 5 | candidate |
| 31.58605 d | 26030 | 2.48 | 6.665 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 31.97762 d | 29710 | 1.91 | 6.629 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 3.328734 d | 14080 | 0.687 | 6.528 | 21 | candidate |
| 40.73503 d | 16150 | 5.76 | 6.486 | 2 | alias (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-943 b subtracted; 50,025 points over 1426.41 d, white noise 537.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.30364 d | 346.5 | 1.35 | 5.415 | 27 | candidate |
| 2.233409 d | 115 | 0.874 | 5.375 | 0 |  (0 transits with data) |
| 0.7243035 d | 97.44 | 0.389 | 5.352 | 0 |  (0 transits with data) |
| 0.820892 d | 93.45 | 0.475 | 5.312 | 0 |  (0 transits with data) |
| 37.80622 d | 277.3 | 2.35 | 5.307 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

