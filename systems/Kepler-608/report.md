# Kepler-608

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270786157 | 3 | 2 min | 54,837 | 2460340 to 2460559 |
| Kepler | kplr008565266 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-608 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.96) | — | — | — | — | — | — | — | not run |
| Kepler | 212 | 206 | 7.33 | — | — | — | — | — | — | no posterior, 206 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.96; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 206 times over 4.0 yr; T0 2455669.780966 ± 0.000369, P 6.41250784 ± 5.7e-6 d; χ²ᵣ 1.115, scatter 8.333 min (median error 7.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 803.3 ± 949 ms/yr (ΔBIC 4.529).

![O − C of Kepler-608 b](figures/Kepler-608_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-608 b subtracted; 54,576 points over 219.426 d, white noise 17140 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.62227 d | 24540 | 0.518 | 7.112 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 8, 3.5σ; another planet's transit or a gap's edge?)) |
| 14.56151 d | 4137 | 8.1 | 5.922 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 8.811923 d | 9031 | 0.751 | 5.446 | 8 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 23, 5.0σ; another planet's transit or a gap's edge?)) |
| 0.9278756 d | 1977 | 1.31 | 5.156 | 86 | candidate |
| 4.804724 d | 4859 | 1.12 | 4.976 | 16 | residue (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 42, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-608 b subtracted; 64,581 points over 1459.45 d, white noise 252.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.53104 d | 110.9 | 2.03 | 5.599 | 49 | candidate |
| 5.672782 d | 78.28 | 0.737 | 5.178 | 0 |  (0 transits with data) |
| 2.705301 d | 53 | 0.754 | 5.161 | 0 |  (0 transits with data) |
| 3.566949 d | 51.93 | 1.02 | 5.058 | 28 | candidate |
| 5.362127 d | 67.16 | 0.873 | 4.979 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

