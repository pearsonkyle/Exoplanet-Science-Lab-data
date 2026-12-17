# Kepler-257

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273132699 | 2 | 2 min | 32,846 | 2460507 to 2460559 |
| Kepler | kplr009480189 | 20 | 29 min, 59 s | 407,148 | 2454965 to 2456424 |

## Kepler-257 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 451 | folded (SNR 43.3) | — | 0.02509 +0.00074 −0.00082 | 86.52 +0.60 −0.53 | 0.541 +0.060 −0.078 | 8.88 +0.39 −0.34 | 1.788 +0.053 −0.047 | 630 +38 −40 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 484 transits folded at one period: T0 2455694.63532 ± 0.00149, P 2.3826526 ± 0.00000841 d, 627 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-257 b folded, Kepler](figures/Kepler-257_b_kepler_fold.svg)

## Kepler-257 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | 162 | 6.18 | 0.04311 +0.00045 −0.00047 | 89.55 +0.33 −0.45 | 0.134 +0.126 −0.099 | 16.79 +0.22 −0.38 | 3.093 +0.027 −0.027 | 1858 +39 −40 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 39 windows (the model integrates over the longer exposure).

**All missions on one line:** 162 times over 4.0 yr; T0 2455646.191247 ± 0.000349, P 6.58147357 ± 5.8e-6 d; χ²ᵣ 1.175, scatter 8.916 min (median error 6.18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1050 ± 883 ms/yr (ΔBIC 3.423).

![O − C of Kepler-257 c](figures/Kepler-257_c_oc.svg)

**Velocities:** no velocities.

![Kepler-257 c folded, Kepler](figures/Kepler-257_c_kepler_fold.svg)

## Kepler-257 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 42 | 5.45 | 0.05027 +0.00086 −0.00071 | 88.88 +0.07 −0.07 | 0.828 +0.017 −0.019 | 42.43 +1.89 −1.69 | 2.867 +0.052 −0.054 | 2527 +87 −71 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 42 times over 3.9 yr; T0 2455638.634565 ± 0.000490, P 24.66449973 ± 3.6e-5 d; χ²ᵣ 1.016, scatter 5.682 min (median error 5.45 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7921 ± 5260 ms/yr (ΔBIC 1.435).

![O − C of Kepler-257 d](figures/Kepler-257_d_oc.svg)

**Velocities:** no velocities.

![Kepler-257 d folded, Kepler](figures/Kepler-257_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-257 b, Kepler-257 c, Kepler-257 d subtracted; 32,653 points over 52.6541 d, white noise 33750 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.855403 d | 8727 | 0.556 | 4.93 | 26 | candidate |
| 0.9273126 d | 6681 | 0.44 | 4.703 | 52 | candidate |
| 0.5938338 d | 8169 | 0.193 | 4.701 | 78 | alias |
| 1.258804 d | 7434 | 0.486 | 4.506 | 34 | candidate |
| 1.179732 d | 7204 | 0.438 | 4.426 | 40 | alias (odd/even depths differ by 3.2σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-257 b, Kepler-257 c, Kepler-257 d subtracted; 406,212 points over 1459.45 d, white noise 456.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.89551 d | 409.3 | 6.36 | 7.959 | 10 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.7; odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (127 and 841 ppm): an eclipsing binary at 185.7910 d?) |
| 95.60418 d | 360.4 | 6.42 | 7.618 | 12 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 11, 5.3σ; another planet's transit or a gap's edge?)) |
| 98.21352 d | 279.5 | 10.6 | 7.087 | 11 | alias (inconsistent depths: χ²/dof 14.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (412 and 159 ppm): an eclipsing binary at 196.4270 d?) |
| 21.4472 d | 128.5 | 10.6 | 7.036 | 52 | unstable (inconsistent depths: χ²/dof 2.8) |
| 54.91778 d | 266.3 | 6.34 | 6.995 | 19 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 20, 8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

