# Kepler-116

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271260980 | 10 | 30 min, 10 min, 2 min | 91,778 | 2458683 to 2460559 |
| Kepler | kplr007831264 | 24 | 29 min, 59 s | 601,740 | 2454965 to 2456424 |

## Kepler-116 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | 188 | 8.7 | 0.02197 +0.00080 −0.00048 | 87.31 +1.45 −1.61 | 0.517 +0.179 −0.249 | 11.01 +1.42 −1.73 | 3.652 +0.055 −0.041 | 482 +36 −21 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler fit: 94 of 188 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 188 times over 4.0 yr; T0 2455602.843809 ± 0.000440, P 5.96871541 ± 6.4e-6 d; χ²ᵣ 1.306, scatter 10.83 min (median error 8.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2786 ± 1190 ms/yr (ΔBIC -1.958).

![O − C of Kepler-116 b](figures/Kepler-116_b_oc.svg)

![Kepler-116 b folded, Kepler](figures/Kepler-116_b_kepler_fold.svg)

## Kepler-116 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 28.4) | — | 0.01624 +0.00087 −0.00088 | 87.25 +0.88 −0.75 | 0.848 +0.050 −0.111 | 17.61 +4.84 −2.94 | 3.174 +0.112 −0.109 | 264 +29 −28 | ok, not converged, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455696.37147 ± 0.00269, P 13.0715011 ± 0.0000835 d, 207 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![Kepler-116 c folded, Kepler](figures/Kepler-116_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-116 b, Kepler-116 c subtracted; 91,375 points over 1875.84 d, white noise 6343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.5489 d | 6247 | 6.69 | 6.698 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 93.80448 d | 4719 | 6.64 | 6.666 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 96.09412 d | 3918 | 6.11 | 6.309 | 3 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (2951 and 7834 ppm): an eclipsing binary at 192.1882 d?) |
| 58.36338 d | 4586 | 4.02 | 6.266 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 41.99783 d | 5394 | 2.59 | 5.683 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-116 b, Kepler-116 c subtracted; 600,297 points over 1459.45 d, white noise 160.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.351316 d | 20.67 | 4.25 | 5.865 | 292 | alias |
| 4.702584 d | 50.53 | 0.757 | 5.847 | 82 | alias |
| 8.842862 d | 32.18 | 3.43 | 5.684 | 140 | alias |
| 0.5274648 d | 14.77 | 0.947 | 5.62 | 724 | alias |
| 1.151533 d | 23.47 | 0.809 | 5.565 | 330 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

