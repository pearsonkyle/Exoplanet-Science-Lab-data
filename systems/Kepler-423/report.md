# Kepler-423

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63452790 | 7 | 2 min | 125,153 | 2459391 to 2460533 |
| Kepler | kplr009651668 | 27 | 29 min, 59 s | 771,226 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 23.38 ppt. ZTF r: 6.192 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-423 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | folded (SNR 21.8) | — | 0.12306 +0.00366 −0.00384 | 87.24 +1.35 −0.87 | 0.379 +0.100 −0.178 | 7.89 +0.30 −0.33 | 2.762 +0.060 −0.060 | 15144 +915 −931 | ok, 66 windows |
| Kepler | 444 | 444 | 0.317 | — | — | — | — | — | — | no posterior, 444 windows |

TESS: too shallow to time transit by transit; all 74 transits folded at one period: T0 2459961.88826 ± 0.00203, P 2.6843285 ± 0.0000165 d, 15100 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 190 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.9 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 444 times over 4.0 yr; T0 2455648.174254 ± 0.000011, P 2.68432847 ± 7.5e-8 d; χ²ᵣ 1.179, scatter 0.3738 min (median error 0.317 min). No flag.

No period stands out in the O − C.

Period change (not significant): 22.99 ± 12.7 ms/yr (ΔBIC 2.252).

![O − C of Kepler-423 b](figures/Kepler-423_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 490 times over 15.22 yr (Kepler 444, TESS 46): dP/dt 1.561 ± 6.25 ms/yr (ΔBIC 6.132). No flag; Q′★ above 3.3e+3 (95%) if the planet raises the tide.

![All published times of Kepler-423 b](figures/Kepler-423_b_baseline.svg)

![Kepler-423 b folded, TESS](figures/Kepler-423_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-423 b subtracted; 124,629 points over 1142.48 d, white noise 20040 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5306375 d | 1918 | 5.59 | 9.56 | 341 | threshold |
| 0.8551211 d | 1606 | 7.99 | 8.086 | 212 | alias |
| 0.5471846 d | 1730 | 5.2 | 8.035 | 325 | candidate |
| 1.061279 d | 1952 | 5.89 | 7.182 | 171 | alias |
| 0.5905443 d | 1424 | 5.3 | 6.496 | 307 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-423 b subtracted; 769,169 points over 1459.45 d, white noise 240.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.684329 d | 882.4 | 0.264 | 48.72 | 190 | residue |
| 1.342165 d | 462.6 | 0.276 | 37.22 | 373 | residue (odd/even depths differ by 35.5σ (902 and 23 ppm): an eclipsing binary at 2.6843 d?) |
| 5.368655 d | 862.6 | 0.278 | 35.05 | 97 | residue (one transit deviates (epoch 48, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ (969 and 741 ppm): an eclipsing binary at 10.7373 d?) |
| 8.052994 d | 1017 | 0.242 | 31.74 | 60 | residue |
| 0.8947769 d | 283.1 | 0.311 | 29.74 | 564 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-423 b subtracted; 894,123 points over 5568.63 d, white noise 1055 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.684327 d | 827.2 | 0.311 | 46.28 | 255 | residue |
| 1.342164 d | 437.6 | 0.299 | 34.03 | 501 | residue (odd/even depths differ by 31.7σ (848 and 38 ppm): an eclipsing binary at 2.6843 d?) |
| 5.368657 d | 850.7 | 0.297 | 33.32 | 130 | residue (odd/even depths differ by 4.5σ (964 and 735 ppm): an eclipsing binary at 10.7373 d?) |
| 8.052996 d | 947.5 | 0.262 | 28.67 | 84 | residue |
| 0.8947756 d | 323.1 | 0.263 | 28.64 | 760 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

