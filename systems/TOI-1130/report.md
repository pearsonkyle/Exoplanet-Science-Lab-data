# TOI-1130

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 254113311 | 5 | 30 min, 2 min | 59,300 | 2458657 to 2461205 |

## TOI-1130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | part by part | — | 0.04610 +0.00081 −0.00081 | 87.52 +0.23 −0.23 | 0.610 +0.035 −0.040 | 14.08 +0.44 −0.42 | 1.880 +0.030 −0.030 | 2125 +76 −74 | ok, 25 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458672.52386 ± null, P 4.0676167 ± 3.13e-12 d, 274 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.097 +0.190 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.04632 +0.00059 −0.00070, i 87.42 +0.15 −0.16°, b 0.628 +0.025 −0.028, a/R★ 13.94 +0.28 −0.30. TOI-1130 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (146 velocities: HARPS post-2015, 71; HARPS15 · DRS 3.3.6 · DACE, 43; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 26; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 6; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 65.62 m/s, mass < 0.1936 M Jup (95%), e 0.836 +0.053 −0.331, ω 207.4 +146.9 −9.7°. The catalogue: K 9.67 m/s, 0.06229777 M Jup, e 0.052162. Also fitted as velocity signals: TOI-1130 c (K 128.6 m/s). The sampler did not converge: the uncertainties are approximate.

![TOI-1130 b folded, TESS](figures/TOI-1130_b_tess_fold.svg)

## TOI-1130 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 13 | 0.503 | 0.57459 +0.10148 −0.37785 | 86.23 +1.20 −0.24 | 1.421 +0.109 −0.442 | 21.79 +0.50 −0.33 | 2.005 +0.018 −0.016 | 330156 +126923 −291448 | ok, 13 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 13 times over 6.9 yr; T0 2459985.488759 ± 0.001680, P 8.34953876 ± 1.5e-5 d; χ²ᵣ 274.5, scatter 8.018 min (median error 0.503 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 279.52 d, half-amplitude 10.43 ± 0.223 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000137 (near the sampling: an alias is possible).

![O − C of TOI-1130 c](figures/TOI-1130_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.097 +0.190 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.17672 +0.03058 −0.01573, i 87.62 +0.12 −0.21°, b 0.935 +0.052 −0.030, a/R★ 22.51 +0.45 −0.49. TOI-1130 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (136 velocities: HARPS post-2015, 72; HARPS15 · DRS 3.3.6 · DACE, 44; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 14; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 6; left out as too coarse for this planet: Gaia RVS): K 123.20 +3.40 −3.90 m/s, mass 1.0110 +0.0300 −0.0318 M Jup (321.3 M⊕), e 0.049 +0.018 −0.017, ω 211.2 +17.5 −19.1°. The catalogue: K 128.59 m/s, 1.05717423 M Jup, e 0.0398. Also fitted as velocity signals: TOI-1130 b (K 6.9 m/s).

![TOI-1130 c folded, TESS](figures/TOI-1130_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1130 b, TOI-1130 c, TOI-1130.02 subtracted; 58,981 points over 2546.53 d, white noise 1099 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.93725 d | 9763 | 1.47 | 57.83 | 2 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 61, -20.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.0σ; odd/even depths differ by 28.9σ (3782 and 12951 ppm): an eclipsing binary at 71.8745 d?; odd/even transits offset by -15.2 min (4.7σ): an eccentric eclipsing binary at 71.8745 d?) |
| 40.42941 d | 9767 | 1.47 | 57.83 | 2 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 54, -20.1σ; another planet's transit or a gap's edge?)) |
| 62.1826 d | 8618 | 1.35 | 50.03 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, -28.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.6σ; odd/even depths differ by 37.4σ (677 and 13507 ppm): an eclipsing binary at 124.3652 d?) |
| 44.04675 d | 7972 | 1.47 | 49.5 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 33, -28.7σ; another planet's transit or a gap's edge?)) |
| 31.09182 d | 7972 | 1.47 | 49.5 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, -28.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ (7972 and 1527 ppm): an eclipsing binary at 62.1836 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

