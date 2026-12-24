# Kepler-584

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158722119 | 3 | 2 min | 48,571 | 2460480 to 2460559 |
| Kepler | kplr006937692 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-584 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | 37 | 11 | 0.03066 +0.00052 −0.00054 | 88.66 +0.18 −0.17 | 0.667 +0.043 −0.057 | 28.34 +1.80 −1.47 | 7.454 +0.103 −0.097 | 940 +32 −33 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.9 yr; T0 2455706.719307 ± 0.001470, P 35.18109346 ± 1.2e-4 d; χ²ᵣ 1.341, scatter 15.33 min (median error 11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2050 ± 20400 ms/yr (ΔBIC 3.597).

![O − C of Kepler-584 b](figures/Kepler-584_b_oc.svg)

**Velocities:** no velocities.

![Kepler-584 b folded, Kepler](figures/Kepler-584_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-584 b subtracted; 48,313 points over 79.3178 d, white noise 23160 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.30685 d | 21170 | 3.54 | 8.958 | 2 | unstable (single event: one transit carries 93% of the SNR²) |
| 27.3515 d | 20530 | 3.65 | 8.606 | 1 |  (1 transit with data; odd/even depths differ by 3.4σ (5922 and 20721 ppm): an eclipsing binary at 54.7030 d?) |
| 28.04069 d | 13620 | 4.33 | 8.513 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (7642 and 18743 ppm): an eclipsing binary at 56.0814 d?) |
| 30.30554 d | 15270 | 3.33 | 8.236 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (7998 and 21391 ppm): an eclipsing binary at 60.6111 d?) |
| 18.7157 d | 9178 | 4.12 | 7.824 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-584 b subtracted; 64,559 points over 1459.45 d, white noise 291.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.48448 d | 213.9 | 2.57 | 5.999 | 16 | candidate |
| 4.882077 d | 87.97 | 0.909 | 5.953 | 0 |  (0 transits with data) |
| 2.377103 d | 61.3 | 0.657 | 5.102 | 0 |  (0 transits with data) |
| 8.998173 d | 94.95 | 1.04 | 5.05 | 17 | candidate |
| 6.383097 d | 64.87 | 1.56 | 4.983 | 198 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
