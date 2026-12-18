# NGTS-35

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 333736132 | 6 | 30 min, 2 min | 81,583 | 2458544 to 2461125 |

## NGTS-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 57.7) | — | 0.35237 +0.02010 −0.02574 | 89.87 +0.00 −0.00 | 1.239 +0.022 −0.029 | 556.81 +1.09 −1.81 | 5.452 +0.032 −0.033 | 124165 +14568 −17475 | ok, not converged, 3 windows |

TESS: too shallow to time transit by transit; all 4 transits folded at one period: T0 2460015.54220 ± 0.0021, P 731.9922841 ± 0.00207 d, 14300 ppm in the fold.

TESS fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (58 velocities: Gaia RVS, 58): the sets are too coarse for this planet: K < 19240 m/s, mass < 1445 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held. The catalogue: K 40.8 m/s, 0.47824548 M Jup, e 0.192.

![NGTS-35 b folded, TESS](figures/NGTS-35_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-35 b subtracted; 81,234 points over 2580.72 d, white noise 3090 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 9.41. Listed: 60.58247 d (12680 ppm, SNR 33.56, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.58247 d | 12680 | 2.14 | 33.56 | 2 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 36, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 5.1σ (15094 and 10469 ppm): an eclipsing binary at 121.1649 d?; odd/even transits offset by -21.4 min (8.8σ): an eccentric eclipsing binary at 121.1649 d?) |
| 67.82445 d | 16310 | 1.49 | 29.8 | 1 | alias (1 transit with data) |
| 57.0342 d | 16290 | 1.49 | 29.78 | 1 | alias (1 transit with data) |
| 78.88035 d | 9506 | 2.13 | 28.1 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -13.2σ; another planet's transit or a gap's edge?)) |
| 72.11918 d | 9506 | 2.13 | 28.1 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.9σ; odd/even depths differ by 18.2σ (15155 and 2884 ppm): an eclipsing binary at 144.2384 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

