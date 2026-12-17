# Kepler-1955

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172372582 | 9 | 30 min, 10 min, 2 min | 87,534 | 2458683 to 2460559 |
| Kepler | kplr005308537 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1955 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 12.8) | — | 0.00806 +0.00033 −0.00032 | 87.94 +0.19 −0.16 | 0.741 +0.031 −0.042 | 20.58 +0.90 −0.83 | 3.607 +0.166 −0.105 | 65 +5 −5 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 102 transits folded at one period: T0 2455689.47562 ± 0.0032, P 14.2651318 ± 0.000108 d, 55.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1955 b folded, Kepler](figures/Kepler-1955_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1955 b subtracted; 87,122 points over 1875.84 d, white noise 3120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.15125 d | 13730 | 3.12 | 16.9 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 22.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.3σ; odd/even depths differ by 25.5σ (2964 and 54199 ppm): an eclipsing binary at 196.3025 d?) |
| 84.44882 d | 11500 | 3.12 | 15.48 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.1σ; odd/even depths differ by 26.3σ (2617 and 54183 ppm): an eclipsing binary at 168.8976 d?) |
| 99.80315 d | 11490 | 3.12 | 15.47 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.1σ; odd/even depths differ by 26.3σ (2616 and 54231 ppm): an eclipsing binary at 199.6063 d?) |
| 75.76672 d | 7912 | 3.14 | 13.63 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 25.8σ; another planet's transit or a gap's edge?)) |
| 96.96593 d | 13090 | 1.32 | 13.51 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.3σ; odd/even depths differ by 11.9σ (4010 and 28068 ppm): an eclipsing binary at 193.9319 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1955 b subtracted; 65,031 points over 1470.42 d, white noise 101.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.90748 d | 43.52 | 4.1 | 6.073 | 31 | candidate |
| 11.70991 d | 31.86 | 2.06 | 6.054 | 117 | candidate |
| 12.58258 d | 48.08 | 0.942 | 5.95 | 0 |  (0 transits with data) |
| 1.253729 d | 18.43 | 0.578 | 5.631 | 0 |  (0 transits with data) |
| 1.63027 d | 13.51 | 1.26 | 5.348 | 451 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

