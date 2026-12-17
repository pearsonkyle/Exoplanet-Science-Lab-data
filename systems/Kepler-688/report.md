# Kepler-688

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 378085713 | 4 | 2 min | 74,711 | 2459391 to 2459824 |
| Kepler | kplr004275191 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-688 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 274 | 274 | 2.15 | 0.08910 +0.00135 −0.00171 | 86.67 +0.49 −0.41 | 0.642 +0.046 −0.063 | 11.05 +0.64 −0.52 | 2.376 +0.027 −0.028 | 7939 +243 −301 | ok, 274 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 274 times over 4.0 yr; T0 2455661.940869 ± 0.000098, P 3.89593637 ± 8.7e-7 d; χ²ᵣ 1.242, scatter 2.392 min (median error 2.15 min). No flag.

No period stands out in the O − C.

Period change (not significant): 344.7 ± 144 ms/yr (ΔBIC -1.482).

![O − C of Kepler-688 b](figures/Kepler-688_b_oc.svg)

**Velocities:** no velocities.

![Kepler-688 b folded, Kepler](figures/Kepler-688_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-688 b subtracted; 74,514 points over 433.571 d, white noise 61170 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.35019 d | 15200 | 5.56 | 6.847 | 6 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |
| 7.267341 d | 12100 | 2.89 | 5.87 | 15 | alias (inconsistent depths: χ²/dof 4.7; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (6227 and 19625 ppm): an eclipsing binary at 14.5347 d?) |
| 14.17626 d | 15170 | 3.63 | 5.779 | 7 | candidate |
| 1.119345 d | 4745 | 2.65 | 5.58 | 94 | candidate |
| 0.5604934 d | 3000 | 3.31 | 5.576 | 187 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-688 b subtracted; 51,692 points over 1459.45 d, white noise 649.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.660634 d | 246 | 0.613 | 5.767 | 0 |  (0 transits with data) |
| 3.339491 d | 188.4 | 0.606 | 5.236 | 0 |  (0 transits with data) |
| 1.65717 d | 134 | 0.521 | 4.887 | 0 |  (0 transits with data) |
| 2.300798 d | 136.8 | 0.683 | 4.809 | 0 |  (0 transits with data) |
| 2.023351 d | 127.9 | 0.656 | 4.68 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

