# NGTS-32

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 309694541 | 1 | 3 min | 9,835 | 2460775 to 2460803 |

## NGTS-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 8.69) | — | 0.23210 +0.00084 −0.00080 | 89.91 +0.06 −0.10 | 0.006 +0.007 −0.004 | 3.95 +0.00 −0.00 | 8.014 +0.006 −0.006 | 53870 +388 −370 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 8 transits folded at one period: T0 2460790.40405 ± 0.00495, P 3.3088642 ± 0.00207 d, 4570 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 73780 m/s, mass < 830.7 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held. The catalogue: K 75.17 m/s, 0.57 M Jup, e 0.

![NGTS-32 b folded, TESS](figures/NGTS-32_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-32 b subtracted; 9,782 points over 27.4266 d, white noise 7272 ppm; periods 0.5 to 13.713 d; the periodogram's noise floor is SNR 271. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.55123 d | 144600 | 10.9 | 273.2 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -81.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 111.2σ; odd/even depths differ by 114.5σ (201945 and 80630 ppm): an eclipsing binary at 27.1025 d?) |
| 6.805179 d | 63920 | 8.8 | 171.2 | 4 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 17279.4; odd/even depths differ by 211.4σ; odd/even depths differ by 210.6σ (161790 and 810 ppm): an eclipsing binary at 13.6104 d?) |
| 4.489304 d | 45330 | 12.7 | 159.4 | 5 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 16285.8; odd/even depths differ by 132.7σ; odd/even depths differ by 132.9σ (95266 and 16778 ppm): an eclipsing binary at 8.9786 d?) |
| 4.690151 d | 41560 | 10.9 | 147.6 | 6 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 13281.9; odd/even depths differ by 67.7σ; odd/even depths differ by 67.4σ (60211 and 22327 ppm): an eclipsing binary at 9.3803 d?) |
| 2.844633 d | 36930 | 4.65 | 104.2 | 9 | unstable (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 6689.2; odd/even depths differ by 43.5σ; odd/even depths differ by 42.7σ (55254 and 24595 ppm): an eclipsing binary at 5.6893 d?; odd/even transits offset by -12.0 min (18.2σ): an eccentric eclipsing binary at 5.6893 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

