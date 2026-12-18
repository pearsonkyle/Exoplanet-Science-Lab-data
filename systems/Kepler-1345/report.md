# Kepler-1345

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63288941 | 9 | 30 min, 10 min, 2 min | 69,498 | 2458683 to 2460533 |
| Kepler | kplr009466429 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1345 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 19.8) | — | 0.01391 +0.00040 −0.00040 | 88.85 +0.16 −0.18 | 0.673 +0.052 −0.059 | 33.41 +2.00 −2.20 | 7.742 +0.170 −0.163 | 194 +11 −11 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455711.32266 ± 0.00678, P 44.6168678 ± 0.000718 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 6488 m/s, mass < 149.8 M Jup (95%), e held.

![Kepler-1345 b folded, Kepler](figures/Kepler-1345_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1345 b subtracted; 69,102 points over 1849.77 d, white noise 6553 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.77393 d | 17810 | 1.26 | 8.881 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 74.21915 d | 17810 | 1.26 | 8.877 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 83.35157 d | 18270 | 1.26 | 8.303 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 79.52051 d | 11870 | 1.26 | 7.466 | 3 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 15.3; odd/even depths differ by 4.9σ; odd/even depths differ by 4.0σ (4865 and 17901 ppm): an eclipsing binary at 159.0410 d?) |
| 80.69567 d | 8628 | 2.73 | 7.184 | 2 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1345 b subtracted; 64,563 points over 1459.45 d, white noise 162.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.75385 d | 132.3 | 6.73 | 10.19 | 15 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 42.9) |
| 92.76576 d | 171.3 | 6.23 | 10.04 | 11 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 32.2; odd/even depths differ by 6.6σ; odd/even depths differ by 6.2σ (292 and 81 ppm): an eclipsing binary at 185.5315 d?) |
| 69.67781 d | 150.7 | 4.15 | 9.73 | 17 | threshold (inconsistent depths: χ²/dof 27.0; odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (45 and 282 ppm): an eclipsing binary at 139.3556 d?) |
| 84.66227 d | 147.9 | 4.3 | 9.68 | 17 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 26.6; odd/even depths differ by 5.7σ; odd/even depths differ by 5.0σ (82 and 233 ppm): an eclipsing binary at 169.3245 d?) |
| 99.58739 d | 122.4 | 7.93 | 9.43 | 12 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 47.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

