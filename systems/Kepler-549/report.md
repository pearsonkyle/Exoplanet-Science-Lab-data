# Kepler-549

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164455792 | 4 | 2 min | 66,591 | 2460340 to 2460559 |
| Kepler | kplr010189546 | 18 | 29 min, 59 s | 154,732 | 2454965 to 2456424 |

## Kepler-549 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | 23 | 13.6 | 0.02866 +0.00070 −0.00066 | 89.75 +0.17 −0.19 | 0.261 +0.169 −0.170 | 59.23 +2.23 −3.40 | 5.486 +0.110 −0.101 | 821 +40 −37 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 23 times over 3.8 yr; T0 2455545.080255 ± 0.002500, P 42.94952339 ± 3.1e-4 d; χ²ᵣ 1.586, scatter 18.67 min (median error 13.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -70650 ± 48400 ms/yr (ΔBIC -0.2425).

![O − C of Kepler-549 b](figures/Kepler-549_b_oc.svg)

**Velocities:** no velocities.

![Kepler-549 b folded, Kepler](figures/Kepler-549_b_kepler_fold.svg)

## Kepler-549 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 9 | 22.9 | 0.02705 +0.00092 −0.00091 | 89.78 +0.11 −0.08 | 0.459 +0.121 −0.215 | 117.49 +8.81 −9.02 | 7.002 +0.199 −0.157 | 732 +50 −49 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 2.9 yr; T0 2455663.817717 ± 0.003690, P 117.03799365 ± 1.7e-3 d; χ²ᵣ 0.983, scatter 18.45 min (median error 22.9 min). No flag.

Period change (not significant): -633000 ± 324000 ms/yr (ΔBIC -1.618).

![O − C of Kepler-549 c](figures/Kepler-549_c_oc.svg)

**Velocities:** no velocities.

![Kepler-549 c folded, Kepler](figures/Kepler-549_c_kepler_fold.svg)

## Kepler-549 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 48 | 5.35 | 0.04383 +0.00083 −0.00083 | 88.84 +0.12 −0.12 | 0.836 +0.026 −0.032 | 41.41 +3.16 −2.72 | 2.833 +0.057 −0.059 | 1921 +74 −72 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 48 times over 3.9 yr; T0 2455664.726440 ± 0.000650, P 24.61483467 ± 3.8e-5 d; χ²ᵣ 1.565, scatter 7.159 min (median error 5.35 min). No flag.

No period stands out in the O − C.

Period change (not significant): 756.5 ± 6270 ms/yr (ΔBIC 3.848).

![O − C of Kepler-549 d](figures/Kepler-549_d_oc.svg)

**Velocities:** no velocities.

![Kepler-549 d folded, Kepler](figures/Kepler-549_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-549 b, Kepler-549 c, Kepler-549 d subtracted; 66,255 points over 219.425 d, white noise 15780 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.43491 d | 9981 | 1.08 | 6.947 | 5 | candidate (single event: one transit carries 60% of the SNR²) |
| 39.65345 d | 23570 | 0.745 | 6.213 | 1 |  (1 transit with data) |
| 38.57779 d | 9924 | 1.35 | 5.942 | 3 | unstable (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.5σ (20239 and 6537 ppm): an eclipsing binary at 77.1556 d?) |
| 17.11727 d | 6340 | 1.32 | 5.876 | 7 | alias (single event: one transit carries 65% of the SNR²) |
| 21.76605 d | 7577 | 1.61 | 5.756 | 4 | unstable (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-549 b, Kepler-549 c, Kepler-549 d subtracted; 154,109 points over 1459.46 d, white noise 308.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.78528 d | 185 | 1.75 | 5.848 | 54 | unstable |
| 11.44603 d | 72.97 | 4.72 | 5.822 | 110 | alias (one transit deviates (epoch 40, 4.0σ; another planet's transit or a gap's edge?)) |
| 12.91099 d | 116.3 | 2.41 | 5.816 | 97 | candidate |
| 10.30623 d | 144.9 | 1.26 | 5.811 | 66 | alias |
| 5.723004 d | 53.86 | 4.37 | 5.767 | 218 | alias (one transit deviates (epoch 81, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

