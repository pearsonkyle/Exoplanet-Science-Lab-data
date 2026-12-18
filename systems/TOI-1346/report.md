# TOI-1346

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219852882 | 42 | 2 min, 10 min | 652,866 | 2458683 to 2460663 |

## TOI-1346 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 525 | folded (SNR 21.7) | — | 0.02807 +0.00170 −0.00138 | 82.97 +0.42 −0.37 | 0.928 +0.009 −0.012 | 7.58 +0.39 −0.32 | 0.792 +0.030 −0.028 | 788 +98 −76 | ok, not converged, 262 windows |

TESS: too shallow to time transit by transit; all 635 transits folded at one period: T0 2459673.15799 ± 0.000624, P 1.7622467 ± 0.00000192 d, 552 ppm in the fold.

TESS fit: 262 of 524 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.551 +0.369 −0.316 g/cm³, every a/R★ from it): Rp/R★ 0.02370 +0.00325 −0.00290, i 82.91 +0.46 −0.42°, b 0.926 +0.021 −0.031, a/R★ 7.48 +0.34 −0.32.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 590.8 m/s, mass < 3.113 M Jup (95%), e held.

![TOI-1346 b folded, TESS](figures/TOI-1346_b_tess_fold.svg)

## TOI-1346 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 171 | folded (SNR 26.5) | — | 0.02681 +0.00071 −0.00074 | 89.51 +0.34 −0.51 | 0.128 +0.132 −0.090 | 15.11 +0.37 −0.40 | 2.820 +0.058 −0.057 | 719 +39 −39 | ok, not converged, 86 windows |

TESS: too shallow to time transit by transit; all 210 transits folded at one period: T0 2459672.68345 ± 0.00247, P 5.5025695 ± 0.0000238 d, 695 ppm in the fold.

TESS fit: 86 of 171 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.551 +0.369 −0.316 g/cm³, every a/R★ from it): Rp/R★ 0.02610 +0.00140 −0.00144, i 89.17 +0.57 −0.67°, b 0.233 +0.179 −0.160, a/R★ 15.98 +0.74 −0.69.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 678 m/s, mass < 5.265 M Jup (95%), e held.

![TOI-1346 c folded, TESS](figures/TOI-1346_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1346 b, TOI-1346 c subtracted; 649,951 points over 1979.43 d, white noise 1978 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.16522 d | 2492 | 1.89 | 15.47 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 30.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.1σ; odd/even depths differ by 15.9σ (5094 and -25 ppm): an eclipsing binary at 194.3304 d?) |
| 71.35432 d | 1523 | 1.85 | 14.83 | 17 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 80.6; odd/even depths differ by 3.9σ; odd/even depths differ by 3.6σ (1063 and 1840 ppm): an eclipsing binary at 142.7086 d?) |
| 58.00168 d | 1212 | 2.7 | 13.82 | 15 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 83.5; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1559 and 784 ppm): an eclipsing binary at 116.0034 d?) |
| 96.16127 d | 2339 | 1.6 | 13.8 | 7 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 123.9; odd/even depths differ by 10.5σ; odd/even depths differ by 10.2σ (3998 and 535 ppm): an eclipsing binary at 192.3225 d?) |
| 90.91593 d | 1672 | 2.2 | 13.78 | 11 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, 32.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 7.8σ (321 and 2345 ppm): an eclipsing binary at 181.8319 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

