# Kepler-20

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158554588 | 10 | 30 min, 2 min | 160,208 | 2458683 to 2460559 |
| Kepler | kplr006850504 | 45 | 29 min, 59 s | 1,786,995 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 4.392 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | not recovered (fold SNR 6.03) | — | — | — | — | — | — | — | not run |
| Kepler | 338 | 318 | 4.6 | 0.01804 +0.00030 −0.00028 | 88.35 +0.85 −0.62 | 0.317 +0.100 −0.160 | 10.98 +0.39 −0.44 | 2.493 +0.020 −0.022 | 326 +11 −10 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.03; 7.1 and above the same search at other phases are needed).

Kepler fit: 64 of 318 windows fitted (one in 5), to keep the fit under 60000 points.

**All missions on one line:** 318 times over 4.0 yr; T0 2455714.117372 ± 0.000195, P 3.69611652 ± 1.9e-6 d; χ²ᵣ 1.394, scatter 7.043 min (median error 4.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -177.3 ± 331 ms/yr (ΔBIC 5.363).

![O − C of Kepler-20 b](figures/Kepler-20_b_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.838 +0.048 −0.098 g/cm³, every a/R★ from it): Rp/R★ 0.01789 +0.00059 −0.00054, i 88.11 +0.56 −0.51°, b 0.362 +0.096 −0.107, a/R★ 10.99 +0.10 −0.20. Kepler-20 f: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (165 velocities: HIRES · Weiss 2024, 40; HARPN HARPN · DRS 3.3.12, 125; left out as too coarse for this planet: Gaia RVS): K 4.02 +0.65 −0.61 m/s, mass 0.0289 +0.0049 −0.0045 M Jup (9.2 M⊕), e 0.095 +0.079 −0.065 (consistent with zero: under 0.227 at 95%). The catalogue: K 4.23 m/s, 0.03051961 M Jup, e 0.083. Also fitted as velocity signals: Kepler-20 g (K 3.4 m/s), Kepler-20 c (K 4.3 m/s), Kepler-20 d (K 2.4 m/s), Kepler-20 f (K 0.3 m/s).

![Kepler-20 b folded, Kepler](figures/Kepler-20_b_kepler_fold.svg)

## Kepler-20 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 8.79) | — | 0.02849 +0.00164 −0.00163 | 89.56 +0.32 −0.48 | 0.169 +0.183 −0.121 | 21.95 +0.74 −0.75 | 3.799 +0.153 −0.183 | 812 +96 −90 | ok, 23 windows |
| Kepler | 116 | 114 | 1.51 | 0.02912 +0.00021 −0.00017 | 89.56 +0.29 −0.31 | 0.171 +0.115 −0.114 | 22.44 +0.28 −0.61 | 3.753 +0.010 −0.010 | 848 +12 −10 | ok, 57 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459617.15691 ± 0.00468, P 10.8540860 ± 0.0000937 d, 811 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 111 windows (the model integrates over the longer exposure).

Kepler fit: 57 of 114 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 114 times over 3.9 yr; T0 2455720.540489 ± 0.000098, P 10.85409008 ± 2.9e-6 d; χ²ᵣ 1.042, scatter 1.938 min (median error 1.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 258.8 ± 503 ms/yr (ΔBIC 4.46).

![O − C of Kepler-20 c](figures/Kepler-20_c_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.838 +0.048 −0.098 g/cm³, every a/R★ from it): Rp/R★ 0.02875 +0.00027 −0.00028, i 89.71 +0.20 −0.28°, b 0.112 +0.107 −0.077, a/R★ 22.54 +0.20 −0.41. Kepler-20 f: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (171 velocities: HIRES · Weiss 2024, 40; HARPN HARPN · DRS 3.3.12, 131; left out as too coarse for this planet: Gaia RVS): K 4.30 +0.66 −0.64 m/s, mass 0.0436 +0.0067 −0.0063 M Jup (13.9 M⊕), e 0.172 +0.086 −0.105 (consistent with zero: under 0.304 at 95%). The catalogue: K 3.38 m/s, 0.03492451 M Jup, e 0.076. Also fitted as velocity signals: Kepler-20 b (K 3.8 m/s), Kepler-20 g (K 3.4 m/s), Kepler-20 d (K 2.2 m/s), Kepler-20 f (K 0.3 m/s).

![Kepler-20 c folded, TESS](figures/Kepler-20_c_tess_fold.svg)

![Kepler-20 c folded, Kepler](figures/Kepler-20_c_kepler_fold.svg)

## Kepler-20 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 2.6 | 0.02612 +0.00025 −0.00022 | 89.86 +0.08 −0.09 | 0.197 +0.118 −0.120 | 83.09 +1.42 −2.68 | 7.185 +0.031 −0.030 | 683 +13 −12 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 14 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 3.8 yr; T0 2455773.843752 ± 0.000854, P 77.61136600 ± 1.9e-4 d; χ²ᵣ 3.155, scatter 4.621 min (median error 2.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 17240 ± 29700 ms/yr (ΔBIC 1.647).

![O − C of Kepler-20 d](figures/Kepler-20_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.838 +0.048 −0.098 g/cm³, every a/R★ from it): Rp/R★ 0.02654 +0.00029 −0.00027, i 89.89 +0.06 −0.06°, b 0.158 +0.085 −0.081, a/R★ 83.64 +0.73 −1.51. Kepler-20 f: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (171 velocities: HIRES · Weiss 2024, 40; HARPN HARPN · DRS 3.3.12, 131; left out as too coarse for this planet: Gaia RVS): K 2.47 +0.65 −0.60 m/s, mass 0.0491 +0.0130 −0.0121 M Jup (15.6 M⊕), e 0.078 +0.117 −0.056 (consistent with zero: under 0.284 at 95%). The catalogue: K 2.12 m/s, 0.04216111 M Jup, e 0.082. Also fitted as velocity signals: Kepler-20 b (K 3.9 m/s), Kepler-20 g (K 3.5 m/s), Kepler-20 c (K 4.2 m/s), Kepler-20 f (K 0.3 m/s).

![Kepler-20 d folded, Kepler](figures/Kepler-20_d_kepler_fold.svg)

## Kepler-20 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 204 | folded (SNR 18.8) | — | 0.00838 +0.00041 −0.00039 | 88.79 +0.79 −0.58 | 0.322 +0.145 −0.210 | 15.19 +0.57 −0.51 | 2.897 +0.173 −0.149 | 70 +7 −6 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 225 transits folded at one period: T0 2455694.65578 ± 0.00252, P 6.0985207 ± 0.0000365 d, 61.6 ppm in the fold.

Kepler fit: 68 of 204 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.838 +0.048 −0.098 g/cm³, every a/R★ from it): Rp/R★ 0.00849 +0.00120 −0.00131, i 88.54 +0.97 −1.02°, b 0.390 +0.271 −0.258, a/R★ 15.34 +0.13 −0.28. Kepler-20 f: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (202 velocities: HIRES · Weiss 2024, 40; HARPN HARPN · DRS 3.3.12, 128; Gaia RVS, 34): the sets are too coarse for this planet: K < 0.7364 m/s, mass < 0.006306 M Jup (95%), e held. The catalogue: K 0.28 m/s, 0.00239123 M Jup, e 0.092.

![Kepler-20 e folded, Kepler](figures/Kepler-20_e_kepler_fold.svg)

## Kepler-20 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 13.5) | — | 0.00854 +0.00058 −0.00065 | 88.88 +0.19 −0.15 | 0.653 +0.075 −0.100 | 33.25 +1.23 −1.29 | 3.448 +0.345 −0.282 | 73 +10 −11 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455692.57367 ± 0.00315, P 19.5776248 ± 0.000146 d, 70.7 ppm in the fold.

Kepler fit: 32 of 63 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.838 +0.048 −0.098 g/cm³, every a/R★ from it): Rp/R★ 0.00755 +0.00399 −0.00287, i 87.50 +1.44 −2.00°, b 1.451 +1.160 −0.832, a/R★ 33.39 +0.29 −0.60. Kepler-20 f: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (202 velocities: HIRES · Weiss 2024, 40; HARPN HARPN · DRS 3.3.12, 129; Gaia RVS, 33): the sets are too coarse for this planet: K < 0.7588 m/s, mass < 0.009429 M Jup (95%), e held. The catalogue: K 0.35 m/s, 0.00440489 M Jup, e 0.094.

![Kepler-20 f folded, Kepler](figures/Kepler-20_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-20 b, Kepler-20 c, Kepler-20 d, Kepler-20 e, Kepler-20 f subtracted; 159,510 points over 1875.84 d, white noise 4109 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.47. Listed: 65.48938 d (11520 ppm, SNR 18.95, 2 transits); 98.27042 d (8072 ppm, SNR 16.55, 2 transits); 87.63739 d (6572 ppm, SNR 15.86, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.48938 d | 11520 | 5.58 | 18.95 | 2 | threshold (single event: one transit carries 100% of the SNR²) |
| 98.27042 d | 8072 | 2.04 | 16.55 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.5σ (11273 and 2883 ppm): an eclipsing binary at 196.5408 d?) |
| 87.63739 d | 6572 | 2.21 | 15.86 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, 7.4σ; another planet's transit or a gap's edge?)) |
| 79.77188 d | 6139 | 2.41 | 15.73 | 3 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 11.1σ (10645 and 2365 ppm): an eclipsing binary at 159.5438 d?) |
| 53.55054 d | 4315 | 2.85 | 14.23 | 3 | threshold (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 82.9; odd/even depths differ by 9.8σ; odd/even depths differ by 8.0σ (1505 and 6546 ppm): an eclipsing binary at 107.1011 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-20 b, Kepler-20 c, Kepler-20 d, Kepler-20 e, Kepler-20 f subtracted; 1,781,255 points over 1459.46 d, white noise 407.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.71037 d | 32.95 | 7.95 | 10.69 | 59 | residue (inconsistent depths: χ²/dof 3.8) |
| 6.098559 d | 18.86 | 5.64 | 8.858 | 206 | residue (inconsistent depths: χ²/dof 2.5) |
| 65.13458 d | 51.55 | 6.86 | 8.636 | 19 | alias (one transit deviates (epoch 3, -3.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.666, 85% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 5.426096 d | 12.42 | 7.6 | 7.728 | 231 | residue (inconsistent depths: χ²/dof 2.5) |
| 3.049319 d | 11.93 | 5.32 | 7.667 | 419 | residue (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (19 and 5 ppm): an eclipsing binary at 6.0986 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-20 b, Kepler-20 c, Kepler-20 d, Kepler-20 e, Kepler-20 f subtracted; 1,941,633 points over 5594.69 d, white noise 410.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.13498 d | 48.75 | 7.45 | 9.058 | 22 | alias (inconsistent depths: χ²/dof 2.8; secondary eclipse at phase 0.667, 85% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 86.84141 d | 53.44 | 6.42 | 7.633 | 15 | unstable (one transit deviates (epoch 12, 4.4σ; another planet's transit or a gap's edge?)) |
| 97.69907 d | 53.38 | 6.17 | 7.343 | 17 | alias (inconsistent depths: χ²/dof 3.1; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (102 and 14 ppm): an eclipsing binary at 195.3981 d?) |
| 48.85092 d | 27.49 | 8.31 | 6.434 | 33 | alias (inconsistent depths: χ²/dof 2.5; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (13 and 42 ppm): an eclipsing binary at 97.7018 d?) |
| 27.03449 d | 25.59 | 6.3 | 6.428 | 53 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

