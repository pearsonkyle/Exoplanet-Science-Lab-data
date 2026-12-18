# Kepler-133

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28089143 | 10 | 30 min, 2 min, 3 min | 139,412 | 2458683 to 2460584 |
| Kepler | kplr010933561 | 18 | 29 min, 59 s | 263,145 | 2454954 to 2456424 |

## Kepler-133 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 23.6) | — | 0.01399 +0.00097 −0.00081 | 85.68 +0.85 −0.81 | 0.920 +0.024 −0.037 | 12.21 +2.39 −1.66 | 2.172 +0.106 −0.104 | 196 +28 −22 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455690.67175 ± 0.00184, P 8.1299966 ± 0.0000353 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.510 +0.084 −0.159 g/cm³, every a/R★ from it): Rp/R★ 0.01386 +0.00076 −0.00061, i 85.63 +0.27 −0.66°, b 0.926 +0.018 −0.017, a/R★ 12.13 +0.63 −1.42.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 2570 m/s, mass < 26.22 M Jup (95%), e held.

![Kepler-133 b folded, Kepler](figures/Kepler-133_b_kepler_fold.svg)

## Kepler-133 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.84) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 32 | 10.4 | 0.01745 +0.00059 −0.00039 | 89.26 +0.49 −0.55 | 0.381 +0.204 −0.239 | 29.45 +1.96 −3.59 | 7.711 +0.114 −0.095 | 304 +21 −14 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 32 times over 4.0 yr; T0 2455680.026775 ± 0.001570, P 31.51774998 ± 1.2e-4 d; χ²ᵣ 1.719, scatter 15.94 min (median error 10.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -27150 ± 18200 ms/yr (ΔBIC -0.3501).

![O − C of Kepler-133 c](figures/Kepler-133_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.510 +0.084 −0.159 g/cm³, every a/R★ from it): Rp/R★ 0.01737 +0.00058 −0.00038, i 89.34 +0.44 −0.56°, b 0.346 +0.216 −0.224, a/R★ 29.93 +1.56 −3.50.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 4234 m/s, mass < 69.88 M Jup (95%), e held.

![Kepler-133 c folded, Kepler](figures/Kepler-133_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-133 b, Kepler-133 c subtracted; 138,804 points over 1900.97 d, white noise 4129 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.99342 d | 4433 | 4.02 | 9.433 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?)) |
| 69.11924 d | 4420 | 4.02 | 9.366 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?)) |
| 62.83129 d | 6926 | 1.2 | 9.347 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.5σ (4321 and 13274 ppm): an eclipsing binary at 125.6626 d?) |
| 94.38963 d | 3330 | 4.37 | 8.714 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (1569 and 8807 ppm): an eclipsing binary at 188.7793 d?) |
| 87.02474 d | 3017 | 4.75 | 8.496 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.5σ (1363 and 8534 ppm): an eclipsing binary at 174.0495 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-133 b, Kepler-133 c subtracted; 262,466 points over 1470.42 d, white noise 110.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.91161 d | 111.2 | 5.58 | 10.41 | 12 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 36.1; odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (148 and 75 ppm): an eclipsing binary at 163.8232 d?) |
| 63.71853 d | 95.91 | 4.73 | 9.134 | 14 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 31.2; odd/even depths differ by 5.2σ; odd/even depths differ by 5.3σ (41 and 153 ppm): an eclipsing binary at 127.4371 d?) |
| 44.24676 d | 95.54 | 3.55 | 8.973 | 19 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.5σ (50 and 145 ppm): an eclipsing binary at 88.4935 d?) |
| 69.80752 d | 65.88 | 8.32 | 8.718 | 16 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 27.3; odd/even depths differ by 7.8σ; odd/even depths differ by 7.7σ (134 and 17 ppm): an eclipsing binary at 139.6150 d?) |
| 94.3817 d | 82.12 | 6.36 | 7.973 | 11 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 6, 15.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

