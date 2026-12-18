# TIC 38825265

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38825265 | 42 | 30 min, 10 min, 3 min | 262,391 | 2458327 to 2461046 |

## TIC 38825265 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 317 | folded (SNR 16.7) | — | 0.03217 +0.00099 −0.00087 | 89.15 +0.59 −0.78 | 0.194 +0.160 −0.133 | 12.97 +0.49 −0.50 | 1.966 +0.055 −0.069 | 1035 +65 −55 | ok, not converged, 315 windows |

TESS: too shallow to time transit by transit; all 367 transits folded at one period: T0 2459686.48597 ± 0.00152, P 3.3133933 ± 0.00000643 d, 842 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3981 m/s, mass < 22.36 M Jup (95%), e held.

![TIC 38825265 b folded, TESS](figures/TIC_38825265_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 38825265 b subtracted; 260,313 points over 2719.05 d, white noise 2168 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 26.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.06664 d | 21040 | 2.99 | 100.7 | 10 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 8586.3; odd/even depths differ by 96.1σ; odd/even depths differ by 98.8σ (218 and 40316 ppm): an eclipsing binary at 192.1333 d?) |
| 94.99339 d | 28540 | 2.95 | 92.53 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 218.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.4σ; odd/even depths differ by 54.5σ (1402 and 39166 ppm): an eclipsing binary at 189.9868 d?) |
| 93.029 d | 23350 | 2.85 | 87.1 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 249.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 84.2σ; odd/even depths differ by 85.0σ (45601 and 481 ppm): an eclipsing binary at 186.0580 d?) |
| 64.03911 d | 15100 | 3.05 | 86.12 | 16 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 5339.7; odd/even depths differ by 39.3σ; odd/even depths differ by 40.2σ (8715 and 22746 ppm): an eclipsing binary at 128.0782 d?) |
| 83.64405 d | 18470 | 2.86 | 77.2 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 254.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.2σ; odd/even depths differ by 47.0σ (1159 and 25836 ppm): an eclipsing binary at 167.2881 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

