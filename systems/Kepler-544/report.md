# Kepler-544

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138571095 | 7 | 2 min | 130,048 | 2459391 to 2460559 |
| Kepler | kplr003964109 | 13 | 29 min, 59 s | 73,482 | 2454965 to 2456424 |

## Kepler-544 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 28.8) | — | 0.01481 +0.00035 −0.00033 | 89.36 +0.41 −0.37 | 0.257 +0.135 −0.159 | 23.01 +0.74 −0.95 | 6.960 +0.135 −0.120 | 219 +11 −10 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455694.56944 ± 0.00615, P 21.4162826 ± 0.000313 d, 218 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-544 b folded, Kepler](figures/Kepler-544_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-544 b subtracted; 129,625 points over 1168.55 d, white noise 10040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.36. Listed: 98.60389 d (24890 ppm, SNR 27, 2 transits); 87.43191 d (22070 ppm, SNR 26.73, 2 transits); 81.18678 d (22820 ppm, SNR 25.93, 2 transits); 75.77432 d (22840 ppm, SNR 25.92, 2 transits); 0.5873739 d (2887 ppm, SNR 20.29, 312 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.60389 d | 24890 | 3.71 | 27 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 4, -15.0σ; another planet's transit or a gap's edge?)) |
| 87.43191 d | 22070 | 4.05 | 26.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.8σ; odd/even depths differ by 24.3σ (4559 and 46628 ppm): an eclipsing binary at 174.8638 d?) |
| 81.18678 d | 22820 | 3.73 | 25.93 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 16.1σ; another planet's transit or a gap's edge?)) |
| 75.77432 d | 22840 | 3.73 | 25.92 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.3σ; odd/even depths differ by 23.1σ (4499 and 46637 ppm): an eclipsing binary at 151.5486 d?) |
| 78.32689 d | 27340 | 2.84 | 23.72 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-544 b subtracted; 73,255 points over 1459.45 d, white noise 167.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5873694 d | 51.76 | 1.31 | 18.04 | 1068 | threshold (secondary eclipse at phase 0.478, 90% of the transit's depth (SNR 16.2): a companion that bright is a star (eclipsing binary)) |
| 0.7342129 d | 53.61 | 1.19 | 15.91 | 572 | threshold (secondary eclipse at phase 0.598, 95% of the transit's depth (SNR 15.0): a companion that bright is a star (eclipsing binary)) |
| 0.8810662 d | 49.42 | 1.61 | 15.84 | 1077 | threshold (secondary eclipse at phase 0.495, 87% of the transit's depth (SNR 13.8): a companion that bright is a star (eclipsing binary)) |
| 1.027906 d | 51.05 | 1.55 | 14.8 | 911 | threshold (secondary eclipse at phase 0.430, 94% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 1.174742 d | 57.11 | 1.22 | 13.56 | 395 | alias (secondary eclipse at phase 0.742, 89% of the transit's depth (SNR 12.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

