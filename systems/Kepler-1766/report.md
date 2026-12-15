# Kepler-1766

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270958237 | 9 | 30 min, 2 min | 129,708 | 2458683 to 2460559 |
| Kepler | kplr009836959 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1766 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 15.3 | 0.01750 +0.00042 −0.00042 | 89.42 +0.04 −0.04 | 0.788 +0.022 −0.024 | 78.48 +3.34 −3.18 | 6.577 +0.152 −0.138 | 306 +15 −14 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.7 yr; T0 2455482.005888 ± 0.002600, P 105.01470748 ± 5.8e-4 d; χ²ᵣ 0.8571, scatter 17.21 min (median error 15.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -21380 ± 109000 ms/yr (ΔBIC 2.601).

![O − C of Kepler-1766 b](figures/Kepler-1766_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1766 b folded, Kepler](figures/Kepler-1766_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1766 b subtracted; 129,169 points over 1875.84 d, white noise 4374 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.04377 d | 1867 | 3.12 | 6.495 | 4 | candidate |
| 52.42628 d | 2243 | 3.13 | 6.348 | 4 | alias (single event: one transit carries 53% of the SNR²) |
| 81.15515 d | 3521 | 1.89 | 6.305 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 74.01245 d | 2451 | 1.47 | 6.128 | 4 | candidate |
| 95.34065 d | 2355 | 4.03 | 6.061 | 2 | unstable (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1766 b subtracted; 65,037 points over 1470.42 d, white noise 97.04 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.525319 d | 27.95 | 0.394 | 6.693 | 0 |  (0 transits with data) |
| 0.942882 d | 16.36 | 0.483 | 5.556 | 0 |  (0 transits with data) |
| 6.673191 d | 23.24 | 1.67 | 5.547 | 197 | candidate |
| 13.21165 d | 29.44 | 2.07 | 5.513 | 100 | candidate |
| 18.29137 d | 35.3 | 1.86 | 5.402 | 75 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

