# Kepler-7

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121660904 | 10 | 30 min, 2 min, 3 min | 155,081 | 2458683 to 2460559 |
| Kepler | kplr005780885 | 29 | 29 min, 59 s | 772,274 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 4.224 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 6.535 d in 1 of 9 seasons (not reliable), rms beyond its errors 5.125 mmag (an upper bound).

## Kepler-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | 49 | 4.91 | 0.08109 +0.00075 −0.00077 | 85.05 +0.58 −0.56 | 0.569 +0.043 −0.049 | 6.60 +0.24 −0.22 | 5.232 +0.041 −0.045 | 6576 +122 −125 | ok, 49 windows |
| Kepler | 263 | 263 | 0.439 | 0.08248 +0.00010 −0.00010 | 85.06 +0.06 −0.04 | 0.568 +0.003 −0.005 | 6.59 +0.02 −0.01 | 5.249 +0.003 −0.003 | 6803 +17 −17 | ok, not converged, 263 windows |

Kepler fit: Short cadence binned to 300 s in 104 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 312 times over 15.3 yr; T0 2455656.130798 ± 0.000021, P 4.88548851 ± 2.4e-7 d; χ²ᵣ 1.315, scatter 1.902 min (median error 0.465 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 8.749 ± 9.7 ms/yr (ΔBIC 4.674).

![O − C of Kepler-7 b](figures/Kepler-7_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 132 transits, TESS 25 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.08253 +0.00012 −0.00013, i 85.05 +0.06 −0.06°, P 4.8854883715 d (+2.6e-7 −2.7e-7), not converged. Each mission alone: Kepler 0.0824779 ± 0.000103, TESS 0.0810925 ± 0.000762 (1.8σ apart).

**Transits and velocities in one fit** (9 velocities: FIES · Latham 2010, 9; left out as too coarse for this planet: Gaia RVS): K 42.35 +4.95 −5.42 m/s, mass 0.4350 +0.0505 −0.0555 M Jup (138.3 M⊕), e held. The catalogue: K 42.9 m/s, 0.441 M Jup, e 0.

**Long baseline:** 312 times over 15.33 yr (Kepler 263, TESS 49): dP/dt 8.749 ± 9.71 ms/yr (ΔBIC 4.93). No flag; Q′★ above 4.5e+3 (95%) if the planet raises the tide.

![All published times of Kepler-7 b](figures/Kepler-7_b_baseline.svg)

![Kepler-7 b folded, TESS](figures/Kepler-7_b_tess_fold.svg)

![Kepler-7 b folded, Kepler](figures/Kepler-7_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-7 b subtracted; 154,420 points over 1875.84 d, white noise 4586 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.54361 d | 1772 | 11.5 | 8.766 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 74.92608 d | 2767 | 3.85 | 8.39 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 54.81669 d | 2285 | 4.22 | 8.147 | 4 | candidate (one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |
| 98.71888 d | 2014 | 11.5 | 8.078 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 50.96237 d | 1731 | 4.58 | 7.906 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-7 b subtracted; 770,692 points over 1470.42 d, white noise 109.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Listed: 0.9771039 d (14.36 ppm, SNR 11.68, 1301 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.885519 d | 192.2 | 0.433 | 22.45 | 103 | residue |
| 2.442819 d | 27.56 | 7.45 | 16.98 | 522 | residue (inconsistent depths: χ²/dof 2.9) |
| 9.771015 d | 172.9 | 0.54 | 15.83 | 53 | residue |
| 1.628511 d | 75.27 | 0.369 | 13.89 | 312 | residue |
| 0.8142549 d | 13.83 | 5.34 | 12.54 | 1566 | variability (inconsistent depths: χ²/dof 1.8; odd/even transits offset by 118.6 min (7.1σ): an eccentric eclipsing binary at 1.6285 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-7 b subtracted; 925,138 points over 5605.67 d, white noise 317.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.885471 d | 161.5 | 0.57 | 22.16 | 150 | residue |
| 2.442806 d | 29.96 | 7.45 | 19.4 | 629 | residue (inconsistent depths: χ²/dof 3.0; secondary eclipse at phase 0.614, 41% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 9.770936 d | 171.8 | 0.545 | 16.29 | 76 | residue |
| 1.628514 d | 69.09 | 0.429 | 14.24 | 447 | residue |
| 7.328188 d | 39.01 | 6.26 | 13.51 | 209 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.659, 73% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
