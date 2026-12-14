# Kepler-1080

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27847814 | 12 | 30 min, 10 min, 3 min, 2 min | 126,484 | 2458683 to 2460584 |
| Kepler | kplr011360571 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1080 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 14 | 17.4 | 0.02339 +0.00067 −0.00050 | 89.71 +0.19 −0.27 | 0.288 +0.220 −0.189 | 57.65 +2.62 −5.61 | 10.014 +0.189 −0.142 | 547 +32 −23 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.4 yr; T0 2455687.616389 ± 0.004680, P 77.25436167 ± 1.0e-3 d; χ²ᵣ 2.741, scatter 34.25 min (median error 17.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -169000 ± 175000 ms/yr (ΔBIC 0.08838).

![O − C of Kepler-1080 b](figures/Kepler-1080_b_oc.svg)

![Kepler-1080 b folded, Kepler](figures/Kepler-1080_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1080 b subtracted; 125,827 points over 1900.97 d, white noise 6183 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.92354 d | 3246 | 4.09 | 7.287 | 4 | candidate (odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (2850 and 8719 ppm): an eclipsing binary at 193.8471 d?) |
| 47.1364 d | 6086 | 0.95 | 7.248 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 99.39813 d | 9693 | 1.92 | 6.975 | 2 | candidate (single event: one transit carries 76% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (6603 and 15623 ppm): an eclipsing binary at 198.7963 d?) |
| 67.45179 d | 8206 | 2.92 | 6.645 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?)) |
| 88.13077 d | 6473 | 1.92 | 6.5 | 2 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1080 b subtracted; 64,566 points over 1459.45 d, white noise 148.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.13116 d | 141.8 | 0.875 | 6.55 | 0 |  (0 transits with data) |
| 23.7736 d | 97.14 | 1.47 | 5.686 | 51 | candidate |
| 20.07666 d | 81.22 | 1.62 | 5.504 | 66 | candidate |
| 26.71928 d | 55.39 | 6.1 | 5.459 | 51 | alias |
| 39.43208 d | 93.61 | 2.4 | 5.422 | 37 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

