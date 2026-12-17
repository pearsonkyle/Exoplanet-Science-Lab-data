# Kepler-580

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237188565 | 7 | 2 min | 123,929 | 2459391 to 2460533 |
| Kepler | kplr005340644 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-580 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | 102 | 8.38 | 0.03507 +0.00068 −0.00066 | 89.61 +0.27 −0.30 | 0.162 +0.119 −0.112 | 23.80 +0.48 −0.67 | 2.688 +0.052 −0.045 | 1230 +48 −46 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 102 times over 3.9 yr; T0 2455713.084209 ± 0.000563, P 8.22240554 ± 1.1e-5 d; χ²ᵣ 0.9386, scatter 8.903 min (median error 8.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3110 ± 1810 ms/yr (ΔBIC 1.659).

![O − C of Kepler-580 b](figures/Kepler-580_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-580 b folded, Kepler](figures/Kepler-580_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-580 b subtracted; 123,405 points over 1142.48 d, white noise 16950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.66875 d | 14810 | 1.41 | 7.078 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 74.135 d | 14800 | 1.41 | 7.071 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 75.6326 d | 12760 | 1.29 | 6.966 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 78.52895 d | 11800 | 1.66 | 6.925 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 2.514173 d | 3443 | 0.583 | 6.243 | 71 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-580 b subtracted; 50,001 points over 1426.41 d, white noise 399.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.88959 d | 672 | 0.379 | 6.592 | 0 |  (0 transits with data) |
| 49.99058 d | 303.3 | 1.77 | 6.183 | 24 | candidate |
| 7.386164 d | 153.4 | 0.851 | 5.317 | 0 |  (0 transits with data) |
| 64.55882 d | 217.7 | 3.73 | 5.312 | 16 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 6.0σ; another planet's transit or a gap's edge?)) |
| 14.77233 d | 172.1 | 1.09 | 4.798 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

