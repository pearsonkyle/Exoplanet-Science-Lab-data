# Kepler-1340

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272183546 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr006964929 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1340 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 75 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 2022 | folded (SNR 23.8) | — | 0.00950 +0.00027 −0.00027 | 87.19 +1.95 −2.70 | 0.150 +0.139 −0.105 | 3.07 +0.10 −0.12 | 1.676 +0.060 −0.052 | 90 +5 −5 | ok, not converged, 2010 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2144 transits folded at one period: T0 2455694.19534 ± 0.00151, P 0.6650254 ± 0.00000238 d, 87.7 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1340 b folded, Kepler](figures/Kepler-1340_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1340 b subtracted; 36,401 points over 52.654 d, white noise 36090 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.74329 d | 9038 | 6.64 | 5.312 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 1.593092 d | 3063 | 3.74 | 4.716 | 33 | candidate |
| 0.5225775 d | 6630 | 0.264 | 4.4 | 98 | alias |
| 1.252877 d | 4171 | 1.39 | 4.288 | 42 | candidate |
| 1.177604 d | 3839 | 1.38 | 4.063 | 45 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1340 b subtracted; 64,607 points over 1459.45 d, white noise 275.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.069948 d | 77.68 | 3.22 | 10.43 | 265 | threshold |
| 10.14034 d | 75.85 | 3.45 | 7.549 | 135 | alias |
| 15.20975 d | 94.89 | 3.49 | 7.501 | 86 | alias |
| 2.534993 d | 38.05 | 2.73 | 6.596 | 521 | alias (odd/even depths differ by 7.6σ; odd/even depths differ by 7.7σ (82 and -7 ppm): an eclipsing binary at 5.0700 d?) |
| 1.690195 d | 31.53 | 2.06 | 5.848 | 786 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

