# Kepler-2000

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350814495 | 9 | 10 min, 2 min, 3 min | 72,237 | 2459391 to 2460559 |
| Kepler | kplr011752906 | 27 | 29 min, 59 s | 1,010,515 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 21.38 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 9.616 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 6.063 mmag (an upper bound).

## Kepler-2000 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 59.2) | — | 0.04785 +0.00086 −0.00068 | 88.09 +0.20 −0.20 | 0.701 +0.035 −0.044 | 21.01 +1.12 −1.02 | 1.812 +0.025 −0.025 | 2289 +83 −65 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455686.60314 ± 0.00148, P 6.3831490 ± 0.0000225 d, 2060 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 109 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 4.442 +0.828 −0.548 g/cm³, every a/R★ from it): Rp/R★ 0.04739 +0.00084 −0.00095, i 88.16 +0.23 −0.19°, b 0.681 +0.037 −0.053, a/R★ 21.23 +1.25 −0.91.

**Velocities:** no velocities.

![Kepler-2000 b folded, Kepler](figures/Kepler-2000_b_kepler_fold.svg)

## Kepler-2000 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 13.1) | — | 0.02393 +0.00102 −0.00105 | 89.51 +0.24 −0.17 | 0.394 +0.117 −0.190 | 46.49 +2.45 −2.41 | 3.195 +0.120 −0.101 | 573 +50 −49 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455679.52953 ± 0.00284, P 20.6180580 ± 0.00014 d, 549 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 4.442 +0.828 −0.548 g/cm³, every a/R★ from it): Rp/R★ 0.02312 +0.00191 −0.00169, i 89.46 +0.31 −0.23°, b 0.439 +0.187 −0.244, a/R★ 46.39 +2.72 −1.99.

**Velocities:** no velocities.

![Kepler-2000 c folded, Kepler](figures/Kepler-2000_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-2000 b, Kepler-2000 c subtracted; 71,894 points over 1168.56 d, white noise 16230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.14759 d | 21190 | 1.5 | 7.621 | 3 | candidate |
| 99.78314 d | 22850 | 1.38 | 7.118 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 64.55064 d | 22210 | 1.38 | 7.075 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 87.03964 d | 18780 | 1.5 | 6.943 | 3 | candidate |
| 13.16972 d | 10820 | 0.74 | 6.764 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-2000 b, Kepler-2000 c subtracted; 1,008,196 points over 1450.04 d, white noise 3296 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.687922 d | 103.3 | 3.23 | 5.978 | 249 | alias (one transit deviates (epoch 260, 5.5σ; another planet's transit or a gap's edge?)) |
| 2.250226 d | 143.5 | 1.19 | 5.969 | 352 | candidate |
| 4.32737 d | 219.3 | 0.959 | 5.914 | 159 | candidate |
| 1.732282 d | 142.4 | 0.889 | 5.803 | 396 | candidate |
| 3.975828 d | 199.6 | 0.992 | 5.639 | 173 | alias (one transit deviates (epoch 220, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-2000 b, Kepler-2000 c subtracted; 1,080,438 points over 5594.69 d, white noise 3441 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.88365 d | 425.6 | 4.17 | 6.089 | 12 | candidate (odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (721 and 224 ppm): an eclipsing binary at 193.7673 d?) |
| 72.4113 d | 356.5 | 4.48 | 5.705 | 17 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 13, 5.1σ; another planet's transit or a gap's edge?)) |
| 78.66032 d | 382.6 | 3.58 | 5.626 | 17 | alias (one transit deviates (epoch 12, 4.5σ; another planet's transit or a gap's edge?)) |
| 62.69102 d | 463.5 | 2.32 | 5.471 | 21 | candidate (one transit deviates (epoch 15, 4.9σ; another planet's transit or a gap's edge?)) |
| 29.52272 d | 465.6 | 1.05 | 5.153 | 32 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 29, 7.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

