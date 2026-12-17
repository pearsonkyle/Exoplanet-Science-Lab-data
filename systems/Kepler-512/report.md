# Kepler-512

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28448711 | 10 | 30 min, 2 min, 3 min | 136,436 | 2458683 to 2460584 |
| Kepler | kplr011259686 | 18 | 29 min, 59 s | 263,145 | 2454954 to 2456424 |

## Kepler-512 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 28 | 8.07 | 0.01945 +0.00026 −0.00024 | 89.37 +0.13 −0.12 | 0.457 +0.063 −0.079 | 41.22 +1.65 −1.58 | 5.818 +0.043 −0.040 | 378 +10 −9 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 28 times over 4.0 yr; T0 2455611.443172 ± 0.001680, P 34.43580679 ± 1.6e-4 d; χ²ᵣ 3.92, scatter 12.24 min (median error 8.07 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 37060 ± 21900 ms/yr (ΔBIC -7.862).

![O − C of Kepler-512 b](figures/Kepler-512_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-512 b folded, Kepler](figures/Kepler-512_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-512 b subtracted; 135,852 points over 1900.97 d, white noise 4101 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.79232 d | 4947 | 1.78 | 7.283 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 86.85549 d | 3909 | 2.11 | 6.986 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 76.16447 d | 2824 | 2.11 | 6.67 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 85.42301 d | 3264 | 2.3 | 6.5 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 94.14253 d | 2643 | 5.31 | 6.264 | 2 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-512 b subtracted; 262,493 points over 1470.42 d, white noise 101.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.14. Listed: 18.52377 d (105 ppm, SNR 9.056, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.52377 d | 105 | 1.04 | 9.056 | 14 | candidate |
| 9.261827 d | 54.76 | 1.18 | 7.179 | 48 | alias (odd/even depths differ by 4.0σ; odd/even depths differ by 5.1σ (18 and 96 ppm): an eclipsing binary at 18.5237 d?) |
| 70.67098 d | 42.67 | 9.26 | 6.139 | 16 | candidate |
| 24.80599 d | 32.28 | 5.46 | 5.508 | 41 | alias |
| 15.736 d | 28.66 | 4.28 | 5.216 | 61 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

