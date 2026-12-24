# KOI-351

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267667295 | 10 | 30 min, 10 min, 2 min | 92,627 | 2458683 to 2460559 |
| Kepler | kplr011442793 | 26 | 29 min, 59 s | 820,868 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 7.626 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## KOI-351 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 154 | folded (SNR 14.9) | — | 0.00915 +0.00045 −0.00045 | 89.16 +0.56 −0.72 | 0.195 +0.160 −0.131 | 13.31 +0.46 −0.51 | 3.941 +0.162 −0.129 | 84 +8 −8 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 161 transits folded at one period: T0 2455692.52236 ± 0.00296, P 7.0082757 ± 0.0000493 d, 91 ppm in the fold.

Kepler fit: 77 of 154 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 8607 m/s, mass < 90.26 M Jup (95%), e held.

![KOI-351 b folded, Kepler](figures/KOI-351_b_kepler_fold.svg)

## KOI-351 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 17.1) | — | 0.01226 +0.00039 −0.00040 | 89.02 +0.61 −0.50 | 0.271 +0.126 −0.168 | 15.75 +0.52 −0.63 | 4.108 +0.116 −0.100 | 150 +10 −10 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 131 transits folded at one period: T0 2455696.26247 ± 0.00345, P 8.7198724 ± 0.0000715 d, 111 ppm in the fold.

Kepler fit: 60 of 119 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 19000 m/s, mass < 237.6 M Jup (95%), e held.

![KOI-351 c folded, Kepler](figures/KOI-351_c_kepler_fold.svg)

## KOI-351 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.03) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 15 | 10.8 | 0.02166 +0.00041 −0.00042 | 89.76 +0.16 −0.14 | 0.243 +0.126 −0.155 | 56.76 +1.67 −2.03 | 7.936 +0.132 −0.080 | 469 +18 −18 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.03; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 3.3 yr; T0 2455649.066939 ± 0.002030, P 59.73685387 ± 3.2e-4 d; χ²ᵣ 1.282, scatter 12.7 min (median error 10.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -97450 ± 57700 ms/yr (ΔBIC -0.9445).

![O − C of KOI-351 d](figures/KOI-351_d_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 7801 m/s, mass < 174.5 M Jup (95%), e held.

![KOI-351 d folded, Kepler](figures/KOI-351_d_kepler_fold.svg)

## KOI-351 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 15.3 | 0.02010 +0.00042 −0.00040 | 89.86 +0.09 −0.11 | 0.181 +0.133 −0.120 | 74.24 +1.75 −2.11 | 9.464 +0.141 −0.185 | 404 +17 −16 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 6 windows (the model integrates over the longer exposure).

**All missions on one line:** 12 times over 3.5 yr; T0 2455702.822313 ± 0.003420, P 91.94031995 ± 8.3e-4 d; χ²ᵣ 1.412, scatter 16.67 min (median error 15.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 204000 ± 138000 ms/yr (ΔBIC -0.5851).

![O − C of KOI-351 e](figures/KOI-351_e_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 9667 m/s, mass < 263.2 M Jup (95%), e held.

![KOI-351 e folded, Kepler](figures/KOI-351_e_kepler_fold.svg)

## KOI-351 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 4 | 10.4 | 0.02095 +0.00065 −0.00069 | 89.87 +0.09 −0.09 | 0.203 +0.143 −0.135 | 91.52 +3.27 −3.24 | 10.302 +0.392 −0.283 | 439 +28 −29 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.1 yr; T0 2455712.278433 ± 0.009280, P 124.91691231 ± 2.7e-3 d; χ²ᵣ 6.336, scatter 17.11 min (median error 10.4 min). No flag.

![O − C of KOI-351 f](figures/KOI-351_f_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 8453 m/s, mass < 258.1 M Jup (95%), e held.

![KOI-351 f folded, Kepler](figures/KOI-351_f_kepler_fold.svg)

## KOI-351 g

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | folded (SNR 83.6) | — | 0.03297 +0.00062 −0.00065 | 89.81 +0.05 −0.04 | 0.430 +0.079 −0.104 | 130.73 +5.60 −5.64 | 11.545 +0.167 −0.142 | 1087 +41 −42 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 7 transits folded at one period: T0 2455611.90879 ± 0.00962, P 210.5764735 ± 0.00481 d, 2140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 9451 m/s, mass < 356.6 M Jup (95%), e held. The catalogue: K 2.27919 m/s, 0.04719528 M Jup, e 0.0292.

![KOI-351 g folded, Kepler](figures/KOI-351_g_kepler_fold.svg)

## KOI-351 h

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 1.1 | 0.08554 +0.00055 −0.00066 | 89.81 +0.02 −0.01 | 0.510 +0.027 −0.036 | 158.87 +3.39 −3.13 | 14.920 +0.074 −0.072 | 7317 +94 −112 | ok, 3 windows |

**All missions on one line:** 3 times over 3.6 yr; T0 2455636.698186 ± 0.016400, P 331.59912395 ± 9.4e-3 d; χ²ᵣ 1461, scatter 25.75 min (median error 1.1 min). No flag.

![O − C of KOI-351 h](figures/KOI-351_h_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 5957 m/s, mass < 246.4 M Jup (95%), e held. The catalogue: K 20.34113 m/s, 0.63870943 M Jup, e 0.0276.

![KOI-351 h folded, Kepler](figures/KOI-351_h_kepler_fold.svg)

## Kepler-90 i

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | not recovered (fold SNR 7.03) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.03; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-90 i, KOI-351 b, KOI-351 c, KOI-351 d, KOI-351 e, KOI-351 f, KOI-351 g, KOI-351 h subtracted; 92,088 points over 1875.84 d, white noise 6279 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.88. Listed: 67.58554 d (21550 ppm, SNR 12.25, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.58554 d | 21550 | 0.386 | 12.25 | 2 | candidate |
| 20.61897 d | 3366 | 1 | 5.854 | 9 | alias |
| 22.91328 d | 2826 | 1.6 | 5.075 | 10 | alias |
| 15.12907 d | 1959 | 1.39 | 5.067 | 17 | unstable (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 74, 7.5σ; another planet's transit or a gap's edge?)) |
| 7.028808 d | 1867 | 0.931 | 4.922 | 26 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-90 i, KOI-351 b, KOI-351 c, KOI-351 d, KOI-351 e, KOI-351 f, KOI-351 g, KOI-351 h subtracted; 818,789 points over 1459.46 d, white noise 893.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Listed: 81.09774 d (332.4 ppm, SNR 26.72, 13 transits); 75.30641 d (308.8 ppm, SNR 24.75, 15 transits); 65.89036 d (269 ppm, SNR 23.07, 17 transits); 43.93107 d (206.3 ppm, SNR 20.36, 26 transits); 40.54878 d (158 ppm, SNR 18.93, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.84301 d | 405.8 | 8.88 | 28.71 | 11 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 415.2; odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (362 and 489 ppm): an eclipsing binary at 191.6860 d?) |
| 70.28854 d | 308.9 | 11 | 27.95 | 15 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 305.1; odd/even depths differ by 11.3σ; odd/even depths differ by 10.9σ (204 and 446 ppm): an eclipsing binary at 140.5771 d?; odd/even transits offset by 121.2 min (6.4σ): an eccentric eclipsing binary at 140.5771 d?) |
| 81.09774 d | 332.4 | 9.76 | 26.72 | 13 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 353.2; odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (398 and 273 ppm): an eclipsing binary at 162.1955 d?) |
| 87.85893 d | 353.2 | 8.57 | 26.3 | 13 | residue (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 345.2; odd/even depths differ by 21.4σ; odd/even depths differ by 21.5σ (13 and 599 ppm): an eclipsing binary at 175.7179 d?) |
| 52.71723 d | 241.4 | 9.98 | 24.86 | 21 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 206.5; odd/even depths differ by 20.5σ; odd/even depths differ by 19.9σ (32 and 421 ppm): an eclipsing binary at 105.4345 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-90 i, KOI-351 b, KOI-351 c, KOI-351 d, KOI-351 e, KOI-351 f, KOI-351 g, KOI-351 h subtracted; 910,863 points over 5594.69 d, white noise 929 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.84445 d | 408.1 | 8.88 | 28.88 | 15 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 302.5; odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (363 and 495 ppm): an eclipsing binary at 191.6889 d?; odd/even transits offset by -60.3 min (3.5σ): an eccentric eclipsing binary at 191.6889 d?) |
| 70.28914 d | 315.7 | 11 | 28.54 | 19 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 238.4; odd/even depths differ by 12.3σ; odd/even depths differ by 11.4σ (208 and 460 ppm): an eclipsing binary at 140.5783 d?; odd/even transits offset by 131.7 min (7.1σ): an eccentric eclipsing binary at 140.5783 d?) |
| 81.09836 d | 333.7 | 9.76 | 26.85 | 16 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 286.2; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (397 and 277 ppm): an eclipsing binary at 162.1967 d?) |
| 52.71708 d | 237.3 | 10.8 | 25.5 | 24 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 192.2; odd/even depths differ by 21.8σ; odd/even depths differ by 20.8σ (30 and 420 ppm): an eclipsing binary at 105.4342 d?) |
| 23.96095 d | 97.58 | 10.2 | 14.73 | 55 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 86.7; odd/even depths differ by 14.8σ; odd/even depths differ by 14.1σ (197 and 9 ppm): an eclipsing binary at 47.9219 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
