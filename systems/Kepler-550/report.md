# Kepler-550

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273376082 | 7 | 2 min | 127,710 | 2459420 to 2460559 |
| Kepler | kplr010616679 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-550 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 5.41) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | 127 | 3.14 | 0.04771 +0.00030 −0.00024 | 89.85 +0.10 −0.13 | 0.046 +0.040 −0.030 | 17.25 +0.11 −0.10 | 3.986 +0.020 −0.023 | 2276 +29 −22 | ok, not converged, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.41; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 127 times over 3.9 yr; T0 2455624.736251 ± 0.000238, P 8.60009964 ± 5.0e-6 d; χ²ᵣ 1.482, scatter 4.37 min (median error 3.14 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 324.1 ± 801 ms/yr (ΔBIC 4.601).

![O − C of Kepler-550 b](figures/Kepler-550_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-550 b folded, Kepler](figures/Kepler-550_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-550 b subtracted; 127,213 points over 1139.22 d, white noise 13930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Listed: 25.28465 d (4889 ppm, SNR 9.079, 8 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.28465 d | 4889 | 3.64 | 9.079 | 8 | threshold |
| 66.37077 d | 7905 | 4.06 | 7.435 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 88.4983 d | 7472 | 2.46 | 6.938 | 3 | alias |
| 58.99887 d | 7472 | 2.46 | 6.938 | 3 | alias |
| 12.64253 d | 2621 | 3.68 | 6.661 | 15 | alias (inconsistent depths: χ²/dof 4.4; odd/even depths differ by 5.7σ; odd/even depths differ by 5.2σ (4757 and 631 ppm): an eclipsing binary at 25.2851 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-550 b subtracted; 51,553 points over 1459.45 d, white noise 266.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.26502 d | 199.8 | 3.58 | 7.733 | 20 | candidate (inconsistent depths: χ²/dof 5.4; odd/even depths differ by 4.0σ; odd/even depths differ by 3.0σ (137 and 294 ppm): an eclipsing binary at 100.5300 d?) |
| 41.38303 d | 134.9 | 5.86 | 7.68 | 25 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 7.5) |
| 82.77059 d | 238.9 | 3.74 | 7.153 | 11 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.0) |
| 60.25535 d | 139.2 | 5.71 | 6.84 | 19 | residue (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 5, 10.0σ; another planet's transit or a gap's edge?)) |
| 70.96678 d | 211.2 | 3.01 | 6.522 | 15 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 6.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

