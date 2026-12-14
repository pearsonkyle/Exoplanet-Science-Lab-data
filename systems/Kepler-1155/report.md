# Kepler-1155

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121785676 | 2 | 2 min | 34,509 | 2460480 to 2460533 |
| Kepler | kplr004454934 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1155 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.98) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 18) | — | 0.01800 +0.00075 −0.00079 | 89.18 +0.39 −0.31 | 0.648 +0.117 −0.237 | 45.11 +9.10 −6.54 | 4.430 +0.092 −0.093 | 324 +27 −28 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455709.48702 ± 0.00392, P 33.4699255 ± 0.000311 d, 286 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1155 b folded, Kepler](figures/Kepler-1155_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1155 b subtracted; 34,302 points over 53.2489 d, white noise 21560 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.97. Listed: 21.05132 d (17650 ppm, SNR 10.91, 2 transits); 21.66943 d (16510 ppm, SNR 10.23, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.05132 d | 17650 | 4.4 | 10.91 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.4σ (5711 and 29708 ppm): an eclipsing binary at 42.1026 d?) |
| 21.66943 d | 16510 | 7.49 | 10.23 | 2 | candidate (single event: one transit carries 97% of the SNR²; odd/even depths differ by 5.2σ (3942 and 17658 ppm): an eclipsing binary at 43.3389 d?) |
| 17.14653 d | 13880 | 4.78 | 9.93 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?)) |
| 17.79214 d | 17000 | 3.8 | 9.692 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (2961 and 31092 ppm): an eclipsing binary at 35.5843 d?) |
| 25.61436 d | 14250 | 4.29 | 9.631 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.8σ (3602 and 29947 ppm): an eclipsing binary at 51.2287 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1155 b subtracted; 64,582 points over 1459.45 d, white noise 277.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.59777 d | 136.1 | 1.42 | 5.698 | 50 | candidate |
| 18.70784 d | 122.1 | 1.34 | 5.509 | 50 | candidate |
| 10.17631 d | 90.93 | 1.34 | 5.5 | 94 | candidate |
| 15.28145 d | 111.9 | 1.25 | 5.281 | 47 | candidate |
| 9.630811 d | 75.18 | 1.67 | 5.21 | 136 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

