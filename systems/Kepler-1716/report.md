# Kepler-1716

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273035189 | 9 | 2 min, 10 min | 133,717 | 2458683 to 2460559 |
| Kepler | kplr007700622 | 32 | 29 min, 59 s | 1,038,686 | 2454954 to 2456424 |

## Kepler-1716 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 28 | 4.41 | 0.02745 +0.00052 −0.00057 | 89.57 +0.10 −0.08 | 0.457 +0.067 −0.088 | 60.55 +2.53 −2.41 | 4.132 +0.037 −0.042 | 753 +29 −31 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**All missions on one line:** 28 times over 3.9 yr; T0 2455698.088019 ± 0.009410, P 35.58083439 ± 7.6e-4 d; χ²ᵣ 262.1, scatter 72.73 min (median error 4.41 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 2090.6 d, half-amplitude 142.3 ± 8.26 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 8.5e-24 (near the sampling: an alias is possible).

![O − C of Kepler-1716 b](figures/Kepler-1716_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1716 b folded, Kepler](figures/Kepler-1716_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1716 b subtracted; 133,201 points over 1875.85 d, white noise 4373 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82278 d | 66340 | 0.206 | 26.35 | 0 | threshold (0 transits with data) |
| 80.19903 d | 31290 | 0.206 | 19.39 | 1 | threshold (1 transit with data) |
| 71.67881 d | 30660 | 0.206 | 19.39 | 1 | threshold (1 transit with data) |
| 70.17415 d | 30990 | 0.206 | 19.32 | 1 | threshold (1 transit with data) |
| 67.43953 d | 31050 | 0.206 | 19.01 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1716 b subtracted; 1,034,856 points over 1470.43 d, white noise 501.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.02756 d | 107.6 | 0.772 | 7.181 | 30 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 25, 10.6σ; another planet's transit or a gap's edge?)) |
| 91.64481 d | 122.2 | 1.89 | 6.927 | 13 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 10.1σ; another planet's transit or a gap's edge?)) |
| 15.5427 d | 67.43 | 1.19 | 6.746 | 52 | candidate |
| 1.419438 d | 12.87 | 2.56 | 6.717 | 773 | candidate (one transit deviates (epoch 1033, 3.8σ; another planet's transit or a gap's edge?)) |
| 20.81348 d | 76.64 | 1.03 | 6.377 | 36 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 29, 9.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

