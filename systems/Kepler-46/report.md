# Kepler-46

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158992508 | 4 | 2 min | 68,824 | 2460313 to 2460559 |
| Kepler | kplr007109675 | 34 | 29 min, 59 s | 1,154,787 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 29.01 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.286 mmag (an upper bound). ZTF r: 14.68 d in 1 of 11 seasons (not reliable), rms beyond its errors 4.851 mmag (an upper bound).

## Kepler-46 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 30 | 1.77 | 0.08155 +0.00096 −0.00102 | 89.33 +0.06 −0.05 | 0.621 +0.029 −0.036 | 52.71 +1.53 −1.36 | 4.357 +0.027 −0.028 | 6651 +157 −165 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**All missions on one line:** 30 times over 3.9 yr; T0 2455725.313385 ± 0.004870, P 33.60177060 ± 3.7e-4 d; χ²ᵣ 459.6, scatter 38.74 min (median error 1.77 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 189.04 d, half-amplitude 51.13 ± 0.499 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.95e-8.

![O − C of Kepler-46 b](figures/Kepler-46_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.363 +0.234 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.08163 +0.00109 −0.00113, i 89.31 +0.06 −0.06°, b 0.623 +0.034 −0.037, a/R★ 52.05 +1.66 −1.53.

**Velocities:** no velocities.

![Kepler-46 b folded, Kepler](figures/Kepler-46_b_kepler_fold.svg)

## Kepler-46 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 19.4) | — | 0.01801 +0.00064 −0.00071 | 89.48 +0.35 −0.41 | 0.163 +0.128 −0.110 | 18.06 +0.54 −0.56 | 2.856 +0.089 −0.087 | 324 +23 −25 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 188 transits folded at one period: T0 2455695.08137 ± 0.00248, P 6.7665521 ± 0.0000398 d, 308 ppm in the fold.

Kepler fit: 86 of 172 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.363 +0.234 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.01756 +0.00146 −0.00160, i 88.93 +0.72 −0.74°, b 0.330 +0.231 −0.220, a/R★ 17.88 +0.57 −0.52.

**Velocities:** no velocities.

![Kepler-46 d folded, Kepler](figures/Kepler-46_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-46 b, Kepler-46 d subtracted; 68,438 points over 246.344 d, white noise 30930 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.858497 d | 5655 | 1.05 | 5.029 | 34 | candidate |
| 37.56002 d | 9169 | 3.94 | 4.951 | 4 | residue (one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 21.54983 d | 10670 | 2.11 | 4.901 | 5 | unstable |
| 6.194394 d | 8602 | 0.847 | 4.883 | 17 | candidate |
| 7.50501 d | 4264 | 3.76 | 4.499 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-46 b, Kepler-46 d subtracted; 1,151,738 points over 1459.46 d, white noise 1912 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.45059 d | 345.3 | 2.84 | 7.485 | 20 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 15, 8.4σ; another planet's transit or a gap's edge?)) |
| 94.75877 d | 352.1 | 4.36 | 7.476 | 12 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 11, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (490 and 186 ppm): an eclipsing binary at 189.5175 d?) |
| 47.3844 d | 179 | 6.32 | 6.973 | 24 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 22, 6.6σ; another planet's transit or a gap's edge?)) |
| 84.90804 d | 300 | 5.17 | 6.835 | 12 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 10, 6.0σ; another planet's transit or a gap's edge?)) |
| 5.383354 d | 172.8 | 0.712 | 6.007 | 144 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-46 b, Kepler-46 d subtracted; 1,220,741 points over 5594.69 d, white noise 1939 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.76384 d | 448.5 | 2.81 | 7.547 | 12 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 11, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (645 and 206 ppm): an eclipsing binary at 189.5277 d?) |
| 96.02773 d | 475.8 | 2.11 | 7.252 | 14 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 8, 6.3σ; another planet's transit or a gap's edge?)) |
| 47.38429 d | 181.4 | 6.38 | 7.172 | 25 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 22, 6.5σ; another planet's transit or a gap's edge?)) |
| 84.90317 d | 260.5 | 6.09 | 6.787 | 14 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 10, 6.5σ; another planet's transit or a gap's edge?)) |
| 48.0144 d | 301.2 | 2.24 | 6.558 | 26 | unstable (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 17, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.3σ (462 and 160 ppm): an eclipsing binary at 96.0288 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

