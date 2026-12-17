# Kepler-632

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169181786 | 8 | 30 min, 10 min, 2 min | 82,893 | 2458683 to 2460559 |
| Kepler | kplr005121511 | 17 | 29 min, 59 s | 86,931 | 2454954 to 2456424 |

## Kepler-632 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 41 | 6.21 | 0.02658 +0.00044 −0.00040 | 89.00 +0.04 −0.04 | 0.835 +0.013 −0.013 | 47.91 +1.40 −1.26 | 2.943 +0.063 −0.051 | 706 +24 −21 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 41 times over 3.9 yr; T0 2455644.717121 ± 0.000860, P 30.99664820 ± 6.0e-5 d; χ²ᵣ 1.695, scatter 7.782 min (median error 6.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): 383.5 ± 10300 ms/yr (ΔBIC 3.711).

![O − C of Kepler-632 b](figures/Kepler-632_b_oc.svg)

**Velocities:** no velocities.

![Kepler-632 b folded, Kepler](figures/Kepler-632_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-632 b subtracted; 82,486 points over 1875.84 d, white noise 3959 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.86046 d | 167900 | 0.766 | 58.26 | 0 | threshold (0 transits with data) |
| 92.71116 d | 129200 | 0.68 | 49.95 | 0 | threshold (0 transits with data) |
| 61.80744 d | 129200 | 0.68 | 49.95 | 0 | alias (0 transits with data) |
| 99.02158 d | 87040 | 0.677 | 40.89 | 1 | threshold (1 transit with data) |
| 89.11503 d | 40460 | 2.32 | 39.94 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 48.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-632 b subtracted; 86,631 points over 1470.42 d, white noise 138.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.99625 d | 49.18 | 1.85 | 5.885 | 93 | candidate |
| 32.54988 d | 73.05 | 1.68 | 5.423 | 39 | unstable |
| 18.08236 d | 55.57 | 1.62 | 5.287 | 66 | candidate |
| 2.109242 d | 30.01 | 0.6 | 5.142 | 8 | candidate |
| 20.42862 d | 74.23 | 0.882 | 5.035 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

