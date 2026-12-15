# Kepler-1806

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399954605 | 3 | 2 min | 45,907 | 2460480 to 2460559 |
| Kepler | kplr011705004 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1806 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 120 | folded (SNR 16) | — | 0.02173 +0.00110 −0.00082 | 89.41 +0.42 −0.47 | 0.254 +0.195 −0.178 | 23.98 +1.68 −1.03 | 2.821 +0.164 −0.254 | 472 +49 −35 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 128 transits folded at one period: T0 2455692.83771 ± 0.00183, P 9.0330179 ± 0.0000392 d, 534 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1806 b folded, Kepler](figures/Kepler-1806_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1806 b subtracted; 45,642 points over 79.3181 d, white noise 46700 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.19676 d | 121900 | 3.47 | 17.12 | 1 | threshold (1 transit with data) |
| 15.79755 d | 48620 | 3.45 | 11.47 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 10.4σ; another planet's transit or a gap's edge?)) |
| 30.93668 d | 49000 | 3.12 | 10.87 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 10.2σ; another planet's transit or a gap's edge?)) |
| 19.89711 d | 34740 | 3.17 | 10.79 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 11.5σ; another planet's transit or a gap's edge?)) |
| 13.75763 d | 20270 | 3.57 | 8.289 | 6 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (9135 and 39416 ppm): an eclipsing binary at 27.5153 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1806 b subtracted; 51,331 points over 1459.45 d, white noise 672.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Listed: 86.34144 d (707.3 ppm, SNR 10.29, 12 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.34144 d | 707.3 | 5.18 | 10.29 | 12 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 22.5; odd/even depths differ by 6.4σ; odd/even depths differ by 6.1σ (234 and 1075 ppm): an eclipsing binary at 172.6829 d?) |
| 63.24085 d | 757.3 | 2.34 | 9.589 | 19 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 1, 11.3σ; another planet's transit or a gap's edge?)) |
| 3.052905 d | 176.3 | 2.02 | 8.808 | 350 | threshold |
| 57.5805 d | 860.8 | 1.77 | 8.789 | 17 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 15.0) |
| 78.67069 d | 816.3 | 2.32 | 8.59 | 14 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 12.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

