# Kepler-473

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120961632 | 8 | 30 min, 10 min, 2 min | 66,541 | 2458683 to 2460533 |
| Kepler | kplr003835670 | 28 | 29 min, 59 s | 771,808 | 2454965 to 2456424 |

## Kepler-473 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | 86 | 5.11 | 0.02842 +0.00030 −0.00026 | 88.81 +0.59 −0.54 | 0.295 +0.115 −0.142 | 14.15 +0.47 −0.62 | 7.750 +0.029 −0.023 | 808 +17 −15 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

**All missions on one line:** 86 times over 3.9 yr; T0 2455647.731643 ± 0.000376, P 14.55728196 ± 1.4e-5 d; χ²ᵣ 1.164, scatter 6.006 min (median error 5.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1862 ± 2460 ms/yr (ΔBIC 3.789).

![O − C of Kepler-473 b](figures/Kepler-473_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-473 b folded, Kepler](figures/Kepler-473_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-473 b subtracted; 66,137 points over 1849.77 d, white noise 4316 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Listed: 95.76973 d (6285 ppm, SNR 11.21, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.76973 d | 6285 | 3.55 | 11.21 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 62.44028 d | 5130 | 5.41 | 10.85 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 91.45562 d | 4981 | 5.41 | 10.12 | 2 | alias (single event: one transit carries 88% of the SNR²) |
| 73.1645 d | 4981 | 5.41 | 10.12 | 2 | alias (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.0σ) |
| 60.97041 d | 4981 | 5.41 | 10.12 | 2 | alias (single event: one transit carries 88% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-473 b subtracted; 769,807 points over 1459.45 d, white noise 160 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.178364 d | 42.22 | 1 | 6.141 | 127 | alias |
| 0.7979024 d | 26.75 | 0.471 | 6.096 | 629 | alias |
| 5.008404 d | 17.06 | 6.43 | 6.002 | 253 | alias |
| 11.71617 d | 60.29 | 1.36 | 5.994 | 88 | alias |
| 1.278454 d | 19.91 | 1.31 | 5.918 | 765 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

