# Kepler-1326

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184417262 | 8 | 30 min, 10 min, 2 min | 85,177 | 2458683 to 2460559 |
| Kepler | kplr004178606 | 15 | 29 min | 52,286 | 2454954 to 2456424 |

## Kepler-1326 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 21 | 11.9 | 0.02280 +0.00047 −0.00042 | 89.57 +0.27 −0.23 | 0.311 +0.137 −0.187 | 41.10 +1.71 −2.39 | 7.678 +0.110 −0.107 | 520 +22 −19 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 21 times over 3.9 yr; T0 2455599.893429 ± 0.004390, P 42.35168707 ± 4.4e-4 d; χ²ᵣ 7.641, scatter 37.88 min (median error 11.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -31290 ± 72500 ms/yr (ΔBIC 1.62).

![O − C of Kepler-1326 b](figures/Kepler-1326_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 2678 m/s, mass < 62.87 M Jup (95%), e held.

![Kepler-1326 b folded, Kepler](figures/Kepler-1326_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1326 b subtracted; 84,768 points over 1875.84 d, white noise 3704 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.4. Listed: 80.56138 d (43160 ppm, SNR 33.43, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.56138 d | 43160 | 5.64 | 33.43 | 2 | candidate (single event: one transit carries 100% of the SNR²) |
| 92.77363 d | 11080 | 5.77 | 19.07 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 24.3σ; another planet's transit or a gap's edge?)) |
| 74.2189 d | 11070 | 5.77 | 19.07 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 27.8σ (2791 and 42791 ppm): an eclipsing binary at 148.4378 d?) |
| 84.45278 d | 11640 | 4.49 | 17.4 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.3σ; odd/even depths differ by 28.3σ (1893 and 48197 ppm): an eclipsing binary at 168.9056 d?) |
| 99.80783 d | 11630 | 4.49 | 17.39 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.3σ; odd/even depths differ by 28.3σ (1893 and 48194 ppm): an eclipsing binary at 199.6157 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1326 b subtracted; 52,102 points over 1470.42 d, white noise 108.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.17266 d | 47 | 7.43 | 5.664 | 177 | candidate |
| 11.96356 d | 57.17 | 9.26 | 5.492 | 93 | candidate |
| 13.99481 d | 61.84 | 9.76 | 5.36 | 71 | alias |
| 19.43824 d | 85.16 | 5.9 | 5.262 | 54 | candidate |
| 0.944235 d | 16.11 | 8.44 | 5.227 | 1156 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

