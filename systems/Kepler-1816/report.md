# Kepler-1816

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27911400 | 5 | 2 min | 84,658 | 2460313 to 2460584 |
| Kepler | kplr012121570 | 21 | 29 min, 59 s | 414,457 | 2454965 to 2456391 |

## Kepler-1816 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 11 | 18 | 0.02669 +0.00083 −0.00088 | 89.66 +0.04 −0.03 | 0.665 +0.041 −0.049 | 113.51 +4.58 −4.29 | 4.815 +0.152 −0.147 | 712 +45 −46 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.5 yr; T0 2455730.678172 ± 0.003260, P 91.50038889 ± 6.8e-4 d; χ²ᵣ 0.4638, scatter 11.76 min (median error 18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5844 ± 128000 ms/yr (ΔBIC 2.396).

![O − C of Kepler-1816 b](figures/Kepler-1816_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1816 b folded, Kepler](figures/Kepler-1816_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1816 b subtracted; 84,208 points over 271.472 d, white noise 11950 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.65396 d | 6372 | 1.17 | 6.127 | 5 | candidate |
| 7.64076 d | 4646 | 0.583 | 5.623 | 16 | candidate |
| 63.98332 d | 7233 | 1.3 | 5.578 | 3 | candidate |
| 17.87077 d | 5855 | 0.697 | 5.54 | 8 | candidate |
| 66.07234 d | 5018 | 3.28 | 5.23 | 2 | untested (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1816 b subtracted; 413,378 points over 1426.42 d, white noise 295 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.14254 d | 267.8 | 0.974 | 6.458 | 6 | alias |
| 47.75681 d | 225.5 | 1.37 | 5.953 | 21 | candidate |
| 9.320265 d | 127.5 | 0.795 | 5.685 | 27 | alias |
| 3.144796 d | 78.72 | 0.678 | 5.625 | 81 | alias |
| 14.33898 d | 145.1 | 0.843 | 5.45 | 18 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

