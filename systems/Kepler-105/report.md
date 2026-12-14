# Kepler-105

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625964 | 12 | 30 min, 2 min | 155,232 | 2458683 to 2460559 |
| Kepler | kplr009579641 | 39 | 29 min, 59 s | 1,387,829 | 2454954 to 2456424 |

## Kepler-105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 6.19) | — | — | — | — | — | — | — | not run |
| Kepler | 215 | 214 | 3.26 | 0.02324 +0.00000 −0.00028 | 87.39 +0.37 −0.00 | 0.567 +0.000 −0.057 | 12.28 +0.57 −0.00 | 2.914 +0.000 −0.015 | 540 +0 −13 | ok, not converged, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 171 windows (the model integrates over the longer exposure).

Kepler fit: 107 of 214 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 214 times over 4.0 yr; T0 2455680.554008 ± 0.000178, P 5.41220891 ± 2.3e-6 d; χ²ᵣ 1.415, scatter 4.804 min (median error 3.26 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 525.8 ± 423 ms/yr (ΔBIC 3.185).

![O − C of Kepler-105 b](figures/Kepler-105_b_oc.svg)

![Kepler-105 b folded, Kepler](figures/Kepler-105_b_kepler_fold.svg)

## Kepler-105 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 43.7) | — | 0.01345 +0.00027 −0.00027 | 87.63 +0.17 −0.17 | 0.628 +0.029 −0.031 | 15.16 +0.42 −0.40 | 2.855 +0.045 −0.036 | 181 +7 −7 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455691.72525 ± 0.0026, P 7.1259400 ± 0.0000437 d, 155 ppm in the fold.

Kepler fit: 56 of 166 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-105 c folded, Kepler](figures/Kepler-105_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-105 b, Kepler-105 c subtracted; 154,509 points over 1875.84 d, white noise 4302 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.13764 d | 3491 | 3.13 | 8.151 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 90.80965 d | 3946 | 2.42 | 8.057 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 60.53977 d | 3946 | 2.42 | 8.057 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 97.10774 d | 2929 | 3.14 | 7.972 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 88.96297 d | 2814 | 6.67 | 7.701 | 3 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-105 b, Kepler-105 c subtracted; 1,383,285 points over 1470.43 d, white noise 484 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.98092 d | 1354 | 1.79 | 68.53 | 9 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 173.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 77.2σ; odd/even depths differ by 78.3σ (22 and 3082 ppm): an eclipsing binary at 183.9618 d?) |
| 99.63657 d | 1226 | 1.84 | 66.29 | 10 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 175.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 79.0σ; odd/even depths differ by 78.8σ (3019 and 45 ppm): an eclipsing binary at 199.2731 d?) |
| 94.77712 d | 1122 | 1.81 | 63.22 | 11 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 177.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 53.3σ; odd/even depths differ by 53.2σ (1937 and 26 ppm): an eclipsing binary at 189.5542 d?) |
| 87.38563 d | 1091 | 1.92 | 62.82 | 11 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 176.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.8σ; odd/even depths differ by 66.6σ (23 and 2325 ppm): an eclipsing binary at 174.7713 d?) |
| 82.78465 d | 1021 | 1.88 | 61.08 | 12 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 178.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.4σ; odd/even depths differ by 59.5σ (2024 and 30 ppm): an eclipsing binary at 165.5693 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

