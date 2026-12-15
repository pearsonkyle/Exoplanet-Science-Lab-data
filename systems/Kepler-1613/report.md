# Kepler-1613

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159180076 | 8 | 2 min | 139,380 | 2459391 to 2460559 |
| Kepler | kplr007747457 | 1 | 29 min | 4,441 | 2455740 to 2455833 |

## Kepler-1613 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 128 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 13.4) | — | 0.01264 +0.00052 −0.00052 | 87.28 +1.88 −2.73 | 0.195 +0.171 −0.134 | 4.04 +0.20 −0.25 | 2.846 +0.157 −0.109 | 160 +13 −13 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455786.60773 ± 0.00218, P 1.5183161 ± 0.000123 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1613 b folded, Kepler](figures/Kepler-1613_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1613 b subtracted; 138,759 points over 1168.55 d, white noise 10400 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.37636 d | 5339 | 5.05 | 8.041 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 67.62787 d | 3885 | 5.95 | 7.521 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 59.17435 d | 3760 | 5.47 | 7.26 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 52.60002 d | 3026 | 5.99 | 7.085 | 4 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 18, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (1605 and 4510 ppm): an eclipsing binary at 105.2000 d?) |
| 57.75339 d | 4309 | 3.91 | 7.001 | 3 | candidate (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (1858 and 5935 ppm): an eclipsing binary at 115.5068 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1613 b subtracted; 4,428 points over 93.3611 d, white noise 191.7 ppm; periods 0.5 to 46.681 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.373389 d | 190.9 | 1.66 | 5.629 | 12 | candidate |
| 1.11996 d | 130 | 0.517 | 5.456 | 0 |  (0 transits with data) |
| 22.79532 d | 312.8 | 1.66 | 5.328 | 4 | candidate |
| 4.348242 d | 193.1 | 0.809 | 5.125 | 0 |  (0 transits with data) |
| 1.221254 d | 101.1 | 0.629 | 4.625 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

