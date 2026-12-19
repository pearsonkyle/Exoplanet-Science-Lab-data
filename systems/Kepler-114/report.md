# Kepler-114

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27011135 | 10 | 30 min, 2 min | 142,882 | 2458683 to 2460559 |
| Kepler | kplr010925104 | 43 | 29 min, 59 s | 1,748,265 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 6.214 ppt. ZTF g: no period in 2 seasons, rms beyond its errors 9.342 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-114 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 1.62) | — | — | — | — | — | — | — | not run |
| Kepler | 237 | folded (SNR 42.1) | — | 0.01655 +0.00044 −0.00044 | 89.12 +0.56 −0.43 | 0.251 +0.113 −0.159 | 16.22 +0.42 −0.45 | 2.398 +0.055 −0.044 | 274 +15 −14 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455678.81888 ± 0.00211, P 5.1885619 ± 0.0000266 d, 270 ppm in the fold.

Kepler fit: 79 of 237 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.940 +0.295 −0.277 g/cm³, every a/R★ from it): Rp/R★ 0.01690 +0.00087 −0.00086, i 89.06 +0.61 −0.55°, b 0.265 +0.150 −0.171, a/R★ 16.11 +0.52 −0.52.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 5886 m/s, mass < 42.86 M Jup (95%), e held.

![Kepler-114 b folded, Kepler](figures/Kepler-114_b_kepler_fold.svg)

## Kepler-114 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | 124 | 7.41 | 0.02257 +0.00041 −0.00044 | 88.95 +0.29 −0.22 | 0.395 +0.069 −0.099 | 21.70 +0.79 −0.72 | 2.673 +0.029 −0.028 | 509 +19 −20 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler fit: 62 of 124 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 124 times over 3.9 yr; T0 2455764.090388 ± 0.000498, P 8.04133685 ± 1.1e-5 d; χ²ᵣ 1.386, scatter 10.74 min (median error 7.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): -878.6 ± 1910 ms/yr (ΔBIC 4.528).

![O − C of Kepler-114 c](figures/Kepler-114_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.940 +0.295 −0.277 g/cm³, every a/R★ from it): Rp/R★ 0.02350 +0.00075 −0.00077, i 88.85 +0.28 −0.23°, b 0.434 +0.072 −0.097, a/R★ 21.58 +0.70 −0.70.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 7576 m/s, mass < 65.81 M Jup (95%), e held.

![Kepler-114 c folded, Kepler](figures/Kepler-114_c_kepler_fold.svg)

## Kepler-114 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 6.17) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | 106 | 2.46 | 0.03556 +0.00038 −0.00036 | 88.87 +0.12 −0.11 | 0.540 +0.036 −0.042 | 27.35 +0.81 −0.77 | 2.907 +0.013 −0.013 | 1264 +27 −25 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.17; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 104 windows (the model integrates over the longer exposure).

**All missions on one line:** 106 times over 3.9 yr; T0 2455741.154301 ± 0.000260, P 11.77614168 ± 8.3e-6 d; χ²ᵣ 2.522, scatter 4.408 min (median error 2.46 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 164.39 d, half-amplitude 3.177 ± 0.332 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 7.68e-8.

![O − C of Kepler-114 d](figures/Kepler-114_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.940 +0.295 −0.277 g/cm³, every a/R★ from it): Rp/R★ 0.03536 +0.00057 −0.00057, i 88.96 +0.15 −0.14°, b 0.504 +0.051 −0.058, a/R★ 27.83 +0.90 −0.90.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 9213 m/s, mass < 93.73 M Jup (95%), e held.

![Kepler-114 d folded, Kepler](figures/Kepler-114_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-114 b, Kepler-114 c, Kepler-114 d subtracted; 142,253 points over 1875.84 d, white noise 6503 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.36046 d | 7797 | 1.4 | 7.487 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (4834 and 25276 ppm): an eclipsing binary at 148.7209 d?) |
| 92.95057 d | 8084 | 1.29 | 7.478 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?)) |
| 47.57044 d | 4727 | 1.18 | 6.802 | 4 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?)) |
| 20.55698 d | 1732 | 1.92 | 5.632 | 12 | candidate (one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?)) |
| 17.83928 d | 1818 | 1.25 | 5.27 | 13 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-114 b, Kepler-114 c, Kepler-114 d subtracted; 1,743,751 points over 1426.42 d, white noise 836.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.68028 d | 103.6 | 3.87 | 7.18 | 26 | threshold |
| 94.20039 d | 121.4 | 4.76 | 6.857 | 13 | candidate |
| 8.443244 d | 55.32 | 1.95 | 6.156 | 148 | alias |
| 10.33616 d | 34.32 | 4.8 | 5.901 | 119 | alias (one transit deviates (epoch 61, 5.0σ; another planet's transit or a gap's edge?)) |
| 4.624936 d | 33.35 | 2.39 | 5.573 | 265 | alias (one transit deviates (epoch 226, 7.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-114 b, Kepler-114 c, Kepler-114 d subtracted; 1,886,797 points over 5594.69 d, white noise 849.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.67988 d | 104.2 | 3.87 | 7.607 | 31 | candidate |
| 94.19862 d | 132.4 | 4.01 | 6.948 | 16 | alias |
| 92.61649 d | 137 | 3.99 | 6.881 | 16 | candidate |
| 85.79591 d | 116.7 | 3.89 | 6.697 | 17 | alias (one transit deviates (epoch 11, 2.8σ; another planet's transit or a gap's edge?)) |
| 37.00162 d | 76 | 4.06 | 6.318 | 38 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

