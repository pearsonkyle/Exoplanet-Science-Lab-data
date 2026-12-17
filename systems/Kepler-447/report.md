# Kepler-447

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48506505 | 12 | 30 min, 2 min | 169,084 | 2458683 to 2460559 |
| Kepler | kplr011017901 | 15 | 29 min | 51,971 | 2454954 to 2456424 |

## Kepler-447 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | folded (SNR 19.4) | — | 0.33716 +0.12678 −0.13040 | 86.54 +0.36 −0.39 | 1.270 +0.131 −0.139 | 20.98 +1.05 −1.05 | 1.203 +0.056 −0.057 | 113676 +101560 −70927 | ok, 30 windows |
| Kepler | 139 | 139 | 0.817 | 0.41147 +0.09569 −0.20370 | 85.63 +0.50 −0.31 | 1.339 +0.100 −0.209 | 19.90 +0.31 −0.38 | 1.161 +0.009 −0.009 | 169308 +87901 −126138 | ok, 139 windows |

TESS: too shallow to time transit by transit; all 46 transits folded at one period: T0 2459623.45790 ± 0.00073, P 7.7943148 ± 0.0000105 d, 3060 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 139 times over 4.0 yr; T0 2455687.336133 ± 0.000044, P 7.79430320 ± 8.0e-7 d; χ²ᵣ 0.6049, scatter 0.7181 min (median error 0.817 min). No flag.

No period stands out in the O − C.

Period change (not significant): -39.14 ± 140 ms/yr (ΔBIC 4.856).

![O − C of Kepler-447 b](figures/Kepler-447_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 143 times over 15.13 yr (Kepler 139, TESS 4): dP/dt 23.1 ± 31.5 ms/yr (ΔBIC 4.426). No flag.

![All published times of Kepler-447 b](figures/Kepler-447_b_baseline.svg)

![Kepler-447 b folded, TESS](figures/Kepler-447_b_tess_fold.svg)

![Kepler-447 b folded, Kepler](figures/Kepler-447_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-447 b subtracted; 168,335 points over 1875.82 d, white noise 2963 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.43. Listed: 76.9441 d (7799 ppm, SNR 22.9, 3 transits); 92.51551 d (8212 ppm, SNR 20.65, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.9441 d | 7799 | 3.2 | 22.9 | 3 | threshold (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 14, -11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 9.5σ (13926 and 6201 ppm): an eclipsing binary at 153.8882 d?; odd/even transits offset by -45.7 min (8.2σ): an eccentric eclipsing binary at 153.8882 d?) |
| 57.70241 d | 6001 | 2.95 | 20.74 | 4 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 73.1; odd/even depths differ by 14.6σ; odd/even depths differ by 14.4σ (1714 and 10106 ppm): an eclipsing binary at 115.4048 d?) |
| 92.51551 d | 8212 | 1.93 | 20.65 | 3 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 94.5) |
| 94.71137 d | 8053 | 1.94 | 19.01 | 3 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 77.7; odd/even depths differ by 10.4σ; odd/even depths differ by 10.6σ (10665 and 17 ppm): an eclipsing binary at 189.4227 d?) |
| 98.24429 d | 5436 | 4.48 | 18.96 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 16, -11.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-447 b subtracted; 51,774 points over 1470.42 d, white noise 89.09 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.462771 d | 144.6 | 26.9 | 15.82 | 172 | unstable (inconsistent depths: χ²/dof 2.7) |
| 3.230207 d | 102.7 | 17.1 | 12.71 | 342 | alias (inconsistent depths: χ²/dof 2.9; odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (45 and 162 ppm): an eclipsing binary at 6.4604 d?) |
| 95.01825 d | 859 | 5.5 | 12.15 | 10 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 50.6; odd/even depths differ by 8.4σ; odd/even depths differ by 7.6σ (1266 and 94 ppm): an eclipsing binary at 190.0365 d?) |
| 12.93192 d | 262.2 | 5.09 | 10.31 | 79 | threshold (inconsistent depths: χ²/dof 8.9; secondary eclipse at phase 0.527, 78% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 62.46157 d | 580.9 | 8.6 | 9.999 | 13 | residue (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 26.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

