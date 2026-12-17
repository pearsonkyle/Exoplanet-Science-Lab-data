# Kepler-41

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271042217 | 6 | 2 min | 109,389 | 2459391 to 2460559 |
| Kepler | kplr009410930 | 22 | 29 min, 59 s | 479,399 | 2454965 to 2456424 |

## Kepler-41 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | folded (SNR 37) | — | 0.10249 +0.00171 −0.00174 | 82.77 +0.79 −0.67 | 0.651 +0.036 −0.046 | 5.17 +0.22 −0.19 | 2.470 +0.052 −0.051 | 10504 +353 −354 | ok, 81 windows |
| Kepler | 650 | 648 | 0.61 | — | — | — | — | — | — | no posterior, 648 windows |

TESS: too shallow to time transit by transit; all 90 transits folded at one period: T0 2459974.61994 ± 0.00183, P 1.8555601 ± 0.00001 d, 10300 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 160 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 2.1 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 648 times over 4.0 yr; T0 2455675.292904 ± 0.000018, P 1.85555750 ± 8.3e-8 d; χ²ᵣ 1.198, scatter 0.7394 min (median error 0.61 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 11.71 ± 13.9 ms/yr (ΔBIC 5.621).

![O − C of Kepler-41 b](figures/Kepler-41_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 664 times over 15.3 yr (Kepler 648, TESS 16): dP/dt -0.1006 ± 7.69 ms/yr (ΔBIC 6.498). No flag; Q′★ above 1.3e+4 (95%) if the planet raises the tide.

![All published times of Kepler-41 b](figures/Kepler-41_b_baseline.svg)

![Kepler-41 b folded, TESS](figures/Kepler-41_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-41 b subtracted; 108,926 points over 1168.55 d, white noise 15700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.17755 d | 6017 | 2.36 | 5.9 | 4 | candidate |
| 52.70905 d | 4695 | 5.5 | 5.831 | 3 | candidate |
| 11.22321 d | 3430 | 1.75 | 5.088 | 13 | candidate |
| 10.99167 d | 4924 | 0.802 | 4.99 | 14 | candidate |
| 5.20433 d | 2203 | 1.79 | 4.893 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-41 b subtracted; 478,382 points over 1459.45 d, white noise 252 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.855559 d | 625.4 | 0.257 | 42.86 | 158 | residue |
| 0.9277781 d | 328 | 0.271 | 32.54 | 317 | residue (odd/even depths differ by 28.0σ (47 and 610 ppm): an eclipsing binary at 1.8556 d?) |
| 3.711112 d | 639.5 | 0.274 | 32.16 | 79 | residue |
| 5.566674 d | 577.4 | 0.314 | 25.24 | 54 | residue |
| 0.6185186 d | 192.1 | 0.316 | 25.22 | 478 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

