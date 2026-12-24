# Kepler-1513

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394177315 | 8 | 30 min, 10 min, 2 min | 69,284 | 2458683 to 2460533 |
| Kepler | kplr004150804 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1513 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 21.2 | 0.42090 +0.24863 −0.25799 | 88.20 +1.40 −1.51 | 5.552 +4.431 −4.363 | 134.03 +5.27 −4.48 | 0.000 +8.666 −0.000 | 177156 +271112 −150618 | ok, 1 window |
| Kepler | 9 | 9 | 0.862 | 0.08102 +0.00033 −0.00033 | 89.87 +0.01 −0.01 | 0.433 +0.019 −0.025 | 150.51 +1.76 −1.43 | 11.004 +0.026 −0.024 | 6564 +53 −54 | ok, 9 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 10 times over 12.8 yr; T0 2455754.043024 ± 0.001260, P 160.88459898 ± 4.5e-4 d; χ²ᵣ 44.47, scatter 42.48 min (median error 0.872 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -20200 ± 50100 ms/yr (ΔBIC -4.915).

![O − C of Kepler-1513 b](figures/Kepler-1513_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 9 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.08100 +0.00034 −0.00029, i 89.87 +0.01 −0.01°, P 160.88465727 d (+6.3e-5 −6.5e-5), converged. Each mission alone: Kepler 0.0810194 ± 0.000329, TESS 0.420899 ± 0.253 (1.34σ apart).

**Velocities:** no useful velocities.

**Long baseline:** 10 times over 12.77 yr (Kepler 9, TESS 1): dP/dt -20200 ± 53100 ms/yr (ΔBIC 2.158). No flag.

![All published times of Kepler-1513 b](figures/Kepler-1513_b_baseline.svg)

![Kepler-1513 b folded, TESS](figures/Kepler-1513_b_tess_fold.svg)

![Kepler-1513 b folded, Kepler](figures/Kepler-1513_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1513 b subtracted; 68,891 points over 1849.77 d, white noise 3665 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.8. Listed: 79.82394 d (28950 ppm, SNR 32.87, 2 transits); 81.48175 d (30970 ppm, SNR 31.76, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.82394 d | 28950 | 2.03 | 32.87 | 2 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 29.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.7σ; odd/even depths differ by 33.1σ (16950 and 101047 ppm): an eclipsing binary at 159.6479 d?) |
| 81.48175 d | 30970 | 1.56 | 31.76 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 31.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.9σ; odd/even depths differ by 33.8σ (18857 and 113671 ppm): an eclipsing binary at 162.9635 d?) |
| 66.88358 d | 18180 | 2.03 | 27.06 | 3 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 726.4) |
| 73.51318 d | 21590 | 2.22 | 26.05 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ (-1038 and 21754 ppm): an eclipsing binary at 147.0264 d?) |
| 65.32887 d | 15540 | 2.41 | 25.12 | 3 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 530.0; odd/even depths differ by 30.6σ; odd/even depths differ by 32.0σ (9419 and 80525 ppm): an eclipsing binary at 130.6577 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1513 b subtracted; 65,008 points over 1470.42 d, white noise 102.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.76739 d | 80.55 | 3.22 | 7.127 | 17 | alias (one transit deviates (epoch 13, 5.4σ; another planet's transit or a gap's edge?)) |
| 29.90771 d | 51.38 | 2.55 | 6.665 | 46 | candidate (one transit deviates (epoch 26, 4.6σ; another planet's transit or a gap's edge?)) |
| 88.58456 d | 84.48 | 2.84 | 6.373 | 14 | candidate (one transit deviates (epoch 7, 4.1σ; another planet's transit or a gap's edge?)) |
| 13.99992 d | 44.77 | 1.41 | 6.225 | 81 | candidate |
| 19.28393 d | 32.52 | 3.42 | 6.046 | 68 | candidate (one transit deviates (epoch 32, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
