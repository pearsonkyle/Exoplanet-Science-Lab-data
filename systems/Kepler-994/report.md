# Kepler-994

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158983792 | 12 | 30 min, 2 min | 166,959 | 2458683 to 2460559 |
| Kepler | kplr010332883 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-994 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 240 | not recovered (fold SNR 4.06) | — | — | — | — | — | — | — | not run |
| Kepler | 1158 | folded (SNR 87.6) | — | 0.02309 +0.00030 −0.00048 | 84.43 +0.83 −0.68 | 0.623 +0.053 −0.062 | 6.47 +0.30 −0.28 | 1.108 +0.018 −0.015 | 533 +14 −22 | ok, not converged, 1144 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1245 transits folded at one period: T0 2455693.76904 ± 0.001, P 1.1511672 ± 0.00000274 d, 467 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 64220 m/s, mass < 295.9 M Jup (95%), e held.

![Kepler-994 b folded, Kepler](figures/Kepler-994_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-994 b subtracted; 166,179 points over 1875.84 d, white noise 8855 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.61538 d | 9466 | 3.02 | 9.149 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 92.89264 d | 9300 | 3.27 | 9.09 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 84.12884 d | 5296 | 2.35 | 7.653 | 4 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 12, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.9σ (1504 and 7298 ppm): an eclipsing binary at 168.2577 d?) |
| 89.04545 d | 4632 | 4.62 | 7.528 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 11, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (8195 and 2456 ppm): an eclipsing binary at 178.0909 d?) |
| 56.08428 d | 3049 | 3.58 | 7.352 | 6 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 18, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (1238 and 4214 ppm): an eclipsing binary at 112.1686 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-994 b subtracted; 64,591 points over 1459.45 d, white noise 240.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.66005 d | 359.6 | 1.94 | 10.13 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 13, 17.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (548 and 186 ppm): an eclipsing binary at 145.3201 d?) |
| 59.85763 d | 303.9 | 1.83 | 10.09 | 21 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 21.7; odd/even depths differ by 5.3σ; odd/even depths differ by 5.0σ (183 and 484 ppm): an eclipsing binary at 119.7153 d?) |
| 82.48454 d | 320.2 | 2.04 | 9.968 | 17 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (183 and 482 ppm): an eclipsing binary at 164.9691 d?) |
| 99.8506 d | 241.4 | 4.72 | 9.773 | 13 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 25.6; odd/even depths differ by 8.5σ; odd/even depths differ by 7.7σ (467 and 84 ppm): an eclipsing binary at 199.7012 d?) |
| 30.50473 d | 154.6 | 2.48 | 8.747 | 45 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 32, 19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.2σ (85 and 232 ppm): an eclipsing binary at 61.0095 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

