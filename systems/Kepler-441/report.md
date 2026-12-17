# Kepler-441

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267667567 | 6 | 2 min | 102,798 | 2459391 to 2460559 |
| Kepler | kplr011284772 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-441 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 5 | 14.9 | 0.02908 +0.00134 −0.00140 | 89.82 +0.02 −0.02 | 0.651 +0.057 −0.066 | 201.73 +9.93 −9.96 | 6.249 +0.282 −0.265 | 846 +80 −80 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 3.4 yr; T0 2455667.779379 ± 0.005430, P 207.24901207 ± 2.3e-3 d; χ²ᵣ 0.6102, scatter 12.68 min (median error 14.9 min). No flag.

![O − C of Kepler-441 b](figures/Kepler-441_b_oc.svg)

**Velocities:** no velocities.

![Kepler-441 b folded, Kepler](figures/Kepler-441_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-441 b subtracted; 102,353 points over 1168.55 d, white noise 27270 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.602 d | 44100 | 1.22 | 10.18 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 67.9515 d | 44100 | 1.22 | 10.18 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 60.40133 d | 44100 | 1.22 | 10.18 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 49.41927 d | 44100 | 1.22 | 10.18 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 45.301 d | 44100 | 1.22 | 10.18 | 2 | alias (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-441 b subtracted; 51,342 points over 1459.45 d, white noise 438.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.501604 d | 127.5 | 1.99 | 7.809 | 236 | threshold |
| 9.00304 d | 178.8 | 1.82 | 7.372 | 115 | alias |
| 58.09155 d | 290.8 | 3.11 | 6.3 | 19 | candidate |
| 65.88466 d | 426.3 | 1.62 | 6.245 | 16 | candidate |
| 49.03602 d | 363.5 | 1.59 | 6.139 | 21 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

