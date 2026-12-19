# Kepler-43

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164892194 | 10 | 30 min, 2 min | 150,561 | 2458683 to 2460559 |
| Kepler | kplr009818381 | 35 | 29 min, 59 s | 1,334,236 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 7.643 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.989 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-43 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | folded (SNR 45.2) | — | 0.08500 +0.00135 −0.00129 | 84.76 +0.59 −0.54 | 0.647 +0.041 −0.046 | 7.09 +0.31 −0.29 | 2.853 +0.049 −0.042 | 7225 +232 −218 | ok, 77 windows |
| Kepler | 367 | 366 | 0.507 | — | — | — | — | — | — | no posterior, 183 windows |

TESS: too shallow to time transit by transit; all 93 transits folded at one period: T0 2459622.51945 ± 0.00228, P 3.0240895 ± 0.0000128 d, 6820 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 300 windows (the model integrates over the longer exposure).

Kepler fit: 183 of 366 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped (time limit reached) with 3.1 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 366 times over 4.0 yr; T0 2455739.584560 ± 0.000021, P 3.02409218 ± 1.5e-7 d; χ²ᵣ 1.255, scatter 0.5953 min (median error 0.507 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -51.88 ± 28.9 ms/yr (ΔBIC 1.866).

![O − C of Kepler-43 b](figures/Kepler-43_b_oc.svg)

**Transits and velocities in one fit** (8 velocities: SOPHIE · Bonomo 2011, 8; left out as too coarse for this planet: Gaia RVS): K 375.50 +14.40 −13.50 m/s, mass 3.2790 +0.1950 −0.1850 M Jup (1042.0 M⊕), e held. The catalogue: K 375 m/s, 3.23 M Jup, e 0.017.

**Long baseline:** 414 times over 15.3 yr (Kepler 366, TESS 48): dP/dt -8.14 ± 7.12 ms/yr (ΔBIC 4.717). No flag; Q′★ above 8.8e+3 (95%) if the planet raises the tide.

![All published times of Kepler-43 b](figures/Kepler-43_b_baseline.svg)

![Kepler-43 b folded, TESS](figures/Kepler-43_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-43 b subtracted; 149,896 points over 1875.84 d, white noise 8690 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.62666 d | 3527 | 6.52 | 6.917 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 82.71104 d | 1967 | 8.4 | 6.524 | 5 | candidate |
| 95.19731 d | 2987 | 7.13 | 6.523 | 3 | alias (single event: one transit carries 58% of the SNR²) |
| 76.80514 d | 2450 | 9.12 | 6.447 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 44.14002 d | 2491 | 3.94 | 6.219 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-43 b subtracted; 1,330,611 points over 1459.45 d, white noise 841 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.74791 d | 120.8 | 6.7 | 6.892 | 19 | alias |
| 3.023775 d | 38.44 | 2.68 | 6.798 | 386 | residue (inconsistent depths: χ²/dof 1.6) |
| 10.33168 d | 65.55 | 2.6 | 6.27 | 115 | alias |
| 17.81224 d | 93.59 | 2.22 | 6.24 | 64 | alias |
| 25.00999 d | 75.73 | 5.42 | 6.224 | 46 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-43 b subtracted; 1,481,209 points over 5594.69 d, white noise 850.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.023414 d | 126.1 | 0.666 | 12.31 | 368 | residue |
| 6.047988 d | 118.8 | 0.986 | 10.01 | 184 | residue |
| 12.09363 d | 183.2 | 0.652 | 8.934 | 89 | residue |
| 1.511724 d | 63.11 | 0.68 | 8.824 | 737 | residue (odd/even depths differ by 8.4σ (4 and 124 ppm): an eclipsing binary at 3.0234 d?) |
| 1.007838 d | 47.64 | 0.702 | 8.268 | 1110 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

