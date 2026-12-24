# TIC 231949697

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 231949697 | 7 | 30 min, 10 min, 2 min, 3 min | 51,327 | 2458468 to 2461046 |

## TIC 231949697 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 209 | folded (SNR 21.6) | — | 0.02630 +0.00063 −0.00073 | 84.48 +0.68 −0.63 | 0.621 +0.045 −0.059 | 6.47 +0.28 −0.27 | 0.884 +0.021 −0.021 | 692 +34 −38 | ok, 205 windows |

TESS: too shallow to time transit by transit; all 231 transits folded at one period: T0 2459756.85999 ± 0.000797, P 0.9072056 ± 9.72e-7 d, 653 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 695.8 m/s, mass < 2.088 M Jup (95%), e held.

![TIC 231949697 b folded, TESS](figures/TIC_231949697_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 231949697 b subtracted; 51,119 points over 2577.55 d, white noise 909.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.44. Listed: 28.53721 d (2457 ppm, SNR 13.97, 7 transits); 14.36974 d (668.5 ppm, SNR 11.13, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.53721 d | 2457 | 0.751 | 13.97 | 7 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 50.0; odd/even depths differ by 4.7σ; odd/even depths differ by 5.3σ (1758 and 3675 ppm): an eclipsing binary at 57.0744 d?) |
| 27.32893 d | 1891 | 4.55 | 13.97 | 2 | residue (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 92, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.0σ (2535 and 1464 ppm): an eclipsing binary at 54.6579 d?; odd/even transits offset by -58.1 min (4.5σ): an eccentric eclipsing binary at 54.6579 d?) |
| 27.7847 d | 2688 | 0.511 | 12.63 | 7 | candidate (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 49.9; odd/even depths differ by 7.2σ; odd/even depths differ by 5.5σ (1430 and 3792 ppm): an eclipsing binary at 55.5694 d?) |
| 21.53896 d | 3821 | 0.469 | 12.05 | 4 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 119, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 6.9σ (4910 and 1008 ppm): an eclipsing binary at 43.0779 d?) |
| 14.36974 d | 668.5 | 3.56 | 11.13 | 14 | threshold (inconsistent depths: χ²/dof 17.5; odd/even transits offset by -68.8 min (6.9σ): an eccentric eclipsing binary at 28.7395 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
