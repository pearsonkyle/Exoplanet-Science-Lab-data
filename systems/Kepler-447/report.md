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

**TESS:** Kepler-447 b subtracted; 168,352 points over 1875.82 d, white noise 2962 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.42. Listed: 76.94473 d (7923 ppm, SNR 23.29, 3 transits); 92.51539 d (8333 ppm, SNR 20.91, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.94473 d | 7923 | 3.2 | 23.29 | 3 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 14, -12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 9.8σ (13942 and 6176 ppm): an eclipsing binary at 153.8895 d?; odd/even transits offset by -44.9 min (7.3σ): an eccentric eclipsing binary at 153.8895 d?) |
| 57.70457 d | 6313 | 2.7 | 21.02 | 4 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 85.5; odd/even depths differ by 16.0σ; odd/even depths differ by 15.3σ (1717 and 10943 ppm): an eclipsing binary at 115.4091 d?) |
| 92.51539 d | 8333 | 1.93 | 20.91 | 3 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 96.7) |
| 94.71134 d | 7886 | 2.11 | 19.08 | 3 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 78.8; odd/even depths differ by 10.6σ; odd/even depths differ by 11.0σ (10520 and -34 ppm): an eclipsing binary at 189.4227 d?) |
| 98.24429 d | 5436 | 4.48 | 19.01 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 16, -11.5σ; another planet's transit or a gap's edge?)) |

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
