# Kepler-466

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27644083 | 11 | 30 min, 10 min, 3 min, 2 min | 94,738 | 2458683 to 2460559 |
| Kepler | kplr010984090 | 25 | 29 min, 59 s | 594,717 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.822 ppt. ZTF g: 2.818 d in 1 of 7 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 3.325 d in 1 of 7 seasons (not reliable), rms beyond its errors 10.95 mmag (an upper bound).

## Kepler-466 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.98) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 26 | 4.17 | 0.02564 +0.00043 −0.00054 | 89.45 +0.19 −0.15 | 0.520 +0.092 −0.153 | 54.25 +4.57 −3.93 | 6.365 +0.048 −0.046 | 657 +22 −27 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.98; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 8 windows (the model integrates over the longer exposure).

**All missions on one line:** 26 times over 3.9 yr; T0 2455631.132489 ± 0.000533, P 51.07923023 ± 6.3e-5 d; χ²ᵣ 0.8647, scatter 3.797 min (median error 4.17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9847 ± 11700 ms/yr (ΔBIC 2.545).

![O − C of Kepler-466 b](figures/Kepler-466_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.208 +0.169 −0.176 g/cm³, every a/R★ from it): Rp/R★ 0.02554 +0.00032 −0.00029, i 89.48 +0.10 −0.11°, b 0.498 +0.072 −0.076, a/R★ 55.02 +2.45 −2.82.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 3157 m/s, mass < 62.12 M Jup (95%), e held.

![Kepler-466 b folded, Kepler](figures/Kepler-466_b_kepler_fold.svg)

## Kepler-466 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 326 | folded (SNR 43.4) | — | 0.01045 +0.00025 −0.00026 | 87.64 +1.30 −0.92 | 0.411 +0.119 −0.214 | 9.97 +0.69 −0.67 | 2.624 +0.055 −0.039 | 109 +5 −5 | ok, 161 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455690.28167 ± 0.00227, P 3.7092162 ± 0.0000199 d, 113 ppm in the fold.

Kepler fit: 161 of 321 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.208 +0.169 −0.176 g/cm³, every a/R★ from it): Rp/R★ 0.00977 +0.00041 −0.00037, i 88.39 +1.06 −1.05°, b 0.271 +0.158 −0.176, a/R★ 9.58 +0.43 −0.49.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1819 m/s, mass < 14.3 M Jup (95%), e held.

![Kepler-466 c folded, Kepler](figures/Kepler-466_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-466 b, Kepler-466 c subtracted; 94,210 points over 1875.84 d, white noise 3372 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.53348 d | 17470 | 0.316 | 13.57 | 0 |  (0 transits with data) |
| 40.09864 d | 10280 | 0.323 | 10.96 | 1 |  (1 transit with data) |
| 93.27188 d | 6129 | 3.77 | 10.25 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 40.55074 d | 6218 | 0.394 | 9.613 | 3 | threshold (odd/even depths differ by 6.9σ (11852 and 2799 ppm): an eclipsing binary at 81.1015 d?) |
| 28.53381 d | 5191 | 0.606 | 8.581 | 4 | threshold (one transit deviates (epoch 38, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (7196 and 3189 ppm): an eclipsing binary at 57.0676 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-466 b, Kepler-466 c subtracted; 593,167 points over 1470.42 d, white noise 97.11 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.56207 d | 54.36 | 1.17 | 6.429 | 41 | alias |
| 25.96143 d | 55.3 | 1.58 | 6.399 | 46 | alias |
| 4.572509 d | 31.19 | 0.782 | 5.916 | 79 | alias (one transit deviates (epoch 84, 3.2σ; another planet's transit or a gap's edge?)) |
| 24.74223 d | 48.28 | 1.49 | 5.685 | 49 | candidate |
| 4.318507 d | 11.43 | 4.44 | 5.472 | 283 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-466 b, Kepler-466 c subtracted; 687,608 points over 5605.67 d, white noise 107.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.83016 d | 34.57 | 4.03 | 4.867 | 32 | alias |
| 85.36265 d | 62.86 | 2.67 | 4.63 | 14 | alias |
| 47.67966 d | 51.19 | 1.71 | 4.31 | 27 | unstable |
| 41.07076 d | 28.47 | 3.83 | 3.838 | 33 |  |
| 28.51619 d | 25.24 | 2.91 | 3.83 | 52 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

