# Kepler-1026

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237192046 | 7 | 2 min | 123,951 | 2459391 to 2460533 |
| Kepler | kplr004813563 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1026 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 26 | 10.1 | 0.02985 +0.00067 −0.00065 | 89.29 +0.07 −0.08 | 0.715 +0.038 −0.042 | 57.38 +2.99 −3.09 | 3.604 +0.082 −0.079 | 891 +40 −38 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 26 times over 3.8 yr; T0 2455605.057293 ± 0.001410, P 36.51577326 ± 1.1e-4 d; χ²ᵣ 1.158, scatter 16.82 min (median error 10.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6464 ± 22000 ms/yr (ΔBIC 3.158).

![O − C of Kepler-1026 b](figures/Kepler-1026_b_oc.svg)

![Kepler-1026 b folded, Kepler](figures/Kepler-1026_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1026 b subtracted; 123,434 points over 1142.48 d, white noise 9896 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Listed: 26.51436 d (6546 ppm, SNR 7.521, 7 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.51436 d | 6546 | 0.934 | 7.521 | 7 | candidate |
| 48.59998 d | 4681 | 3.07 | 6.739 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 52.61534 d | 6055 | 1.57 | 6.545 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 31.08043 d | 3563 | 2.83 | 6.377 | 5 | alias (single event: one transit carries 54% of the SNR²) |
| 74.64051 d | 5107 | 3.07 | 6.169 | 2 | candidate (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1026 b subtracted; 49,995 points over 1426.41 d, white noise 254.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.59058 d | 131.8 | 2.36 | 6.7 | 61 | alias (one transit deviates (epoch 28, 5.9σ; another planet's transit or a gap's edge?)) |
| 36.76364 d | 299.8 | 0.79 | 6.367 | 0 |  (0 transits with data) |
| 93.09257 d | 292.2 | 2.87 | 5.735 | 7 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 5, 4.3σ; another planet's transit or a gap's edge?)) |
| 22.90405 d | 152 | 1.46 | 5.356 | 45 | candidate |
| 3.168852 d | 45.46 | 2.35 | 5.307 | 324 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

