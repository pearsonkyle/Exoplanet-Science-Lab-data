# Kepler-673

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417657148 | 3 | 2 min | 46,223 | 2460480 to 2460559 |
| Kepler | kplr011812062 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-673 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.84) | — | — | — | — | — | — | — | not run |
| Kepler | 358 | 357 | 2.85 | 0.06429 +0.00057 −0.00048 | 89.46 +0.36 −0.64 | 0.108 +0.123 −0.071 | 11.38 +0.11 −0.20 | 2.649 +0.018 −0.017 | 4133 +73 −62 | ok, not converged, 357 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.84; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 357 times over 4.0 yr; T0 2455679.693751 ± 0.000110, P 3.72873170 ± 9.9e-7 d; χ²ᵣ 1.106, scatter 3.213 min (median error 2.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): -130.3 ± 170 ms/yr (ΔBIC 5.231).

![O − C of Kepler-673 b](figures/Kepler-673_b_oc.svg)

**Velocities:** velocity search incomplete.

![Kepler-673 b folded, Kepler](figures/Kepler-673_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-673 b subtracted; 45,961 points over 79.3183 d, white noise 26780 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.87802 d | 17630 | 0.922 | 6.525 | 5 | alias (single event: one transit carries 56% of the SNR²) |
| 23.45292 d | 14340 | 1.47 | 6.446 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 21.23837 d | 17950 | 0.936 | 6.425 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 11.72031 d | 11070 | 1.37 | 6.221 | 7 | candidate |
| 5.292408 d | 10160 | 0.693 | 6.056 | 14 | alias (one transit deviates (epoch 9, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-673 b subtracted; 64,603 points over 1459.45 d, white noise 508.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.761015 d | 128.1 | 0.81 | 5.398 | 0 |  (0 transits with data) |
| 3.51605 d | 142.8 | 0.558 | 5.207 | 0 |  (0 transits with data) |
| 0.843968 d | 108 | 0.228 | 5.141 | 0 |  (0 transits with data) |
| 2.317623 d | 119.1 | 0.516 | 5.109 | 0 |  (0 transits with data) |
| 1.788294 d | 89.06 | 0.702 | 5.104 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

