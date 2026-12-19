# Kepler-1600

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137151626 | 1 | 2 min | 16,769 | 2460313 to 2460340 |
| Kepler | kplr003645438 | 14 | 29 min | 54,968 | 2455185 to 2456424 |

## Kepler-1600 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 14.9 | 0.03349 +0.00133 −0.00156 | 89.93 +0.04 −0.03 | 0.335 +0.132 −0.183 | 259.69 +10.95 −12.05 | 11.046 +0.346 −0.291 | 1122 +91 −102 | ok, 3 windows |

**All missions on one line:** 3 times over 2.1 yr; T0 2455672.245528 ± 0.006110, P 386.37173073 ± 7.2e-3 d; χ²ᵣ 0.09141, scatter 2.812 min (median error 14.9 min). No flag.

![O − C of Kepler-1600 b](figures/Kepler-1600_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.200 +0.279 −0.265 g/cm³, every a/R★ from it): Rp/R★ 0.03364 +0.00148 −0.00148, i 89.92 +0.04 −0.03°, b 0.360 +0.110 −0.181, a/R★ 258.94 +10.51 −10.86.

**Velocities:** no velocities.

![Kepler-1600 b folded, Kepler](figures/Kepler-1600_b_kepler_fold.svg)

## Kepler-1600 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 11.7) | — | 0.01715 +0.00079 −0.00073 | 89.19 +0.53 −0.52 | 0.256 +0.154 −0.164 | 18.13 +0.71 −0.75 | 3.003 +0.111 −0.122 | 294 +28 −24 | ok, 157 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455802.84690 ± 0.00262, P 7.2981304 ± 0.0000535 d, 297 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.200 +0.279 −0.265 g/cm³, every a/R★ from it): Rp/R★ 0.01732 +0.00080 −0.00076, i 89.26 +0.51 −0.55°, b 0.240 +0.160 −0.166, a/R★ 18.37 +0.75 −0.77.

**Velocities:** no velocities.

![Kepler-1600 c folded, Kepler](figures/Kepler-1600_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1600 b, Kepler-1600 c subtracted; 16,662 points over 26.6623 d, white noise 47550 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.689168 d | 17010 | 2.63 | 5.16 | 4 | unstable (single event: one transit carries 50% of the SNR²) |
| 3.720156 d | 14810 | 2.24 | 5.097 | 7 | candidate (single event: one transit carries 56% of the SNR²) |
| 4.058229 d | 18810 | 1.82 | 4.935 | 6 | alias (single event: one transit carries 59% of the SNR²) |
| 6.093548 d | 17980 | 2.43 | 4.932 | 4 | alias (single event: one transit carries 63% of the SNR²; odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (5447 and 30761 ppm): an eclipsing binary at 12.1871 d?) |
| 1.814864 d | 15310 | 0.894 | 4.869 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1600 b, Kepler-1600 c subtracted; 54,805 points over 1238.54 d, white noise 659 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.37028 d | 315 | 2.03 | 6.657 | 65 | candidate |
| 34.73918 d | 291.6 | 3.71 | 5.903 | 33 | alias |
| 29.17465 d | 290.5 | 2.84 | 5.699 | 40 | residue |
| 8.685356 d | 194.4 | 1.75 | 5.387 | 127 | alias (odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (337 and 55 ppm): an eclipsing binary at 17.3707 d?) |
| 0.8095282 d | 154 | 0.257 | 5.303 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

