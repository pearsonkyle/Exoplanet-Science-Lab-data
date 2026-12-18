# Kepler-870

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27455225 | 4 | 2 min | 67,704 | 2460368 to 2460584 |
| Kepler | kplr012020218 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-870 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 22.7) | — | 0.02141 +0.00056 −0.00049 | 89.64 +0.25 −0.31 | 0.185 +0.143 −0.128 | 28.75 +0.74 −1.03 | 5.674 +0.113 −0.105 | 458 +24 −21 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455694.26824 ± 0.00499, P 21.3587063 ± 0.000253 d, 431 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-870 b folded, Kepler](figures/Kepler-870_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-870 b subtracted; 67,366 points over 216.64 d, white noise 18490 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.66037 d | 11690 | 1.22 | 7.203 | 5 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 6, 5.2σ; another planet's transit or a gap's edge?)) |
| 32.63232 d | 12830 | 1.97 | 6.686 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 5, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (24243 and 2832 ppm): an eclipsing binary at 65.2646 d?) |
| 15.17567 d | 8708 | 1.97 | 6.428 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.2σ (1860 and 11743 ppm): an eclipsing binary at 30.3513 d?) |
| 16.21831 d | 8708 | 1.27 | 6.34 | 6 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (2769 and 14626 ppm): an eclipsing binary at 32.4366 d?) |
| 13.49453 d | 8819 | 1.47 | 6.326 | 5 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (3848 and 16313 ppm): an eclipsing binary at 26.9891 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-870 b subtracted; 64,582 points over 1459.45 d, white noise 457 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.384475 d | 149.8 | 0.528 | 5.98 | 0 |  (0 transits with data) |
| 2.522939 d | 119.3 | 0.579 | 5.812 | 0 |  (0 transits with data) |
| 5.326882 d | 106.4 | 1.27 | 5.276 | 139 | alias |
| 0.562157 d | 85.54 | 0.191 | 5.094 | 0 |  (0 transits with data) |
| 5.050463 d | 132.1 | 0.739 | 5.045 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

