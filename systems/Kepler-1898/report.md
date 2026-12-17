# Kepler-1898

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121124617 | 7 | 30 min, 2 min | 107,099 | 2458683 to 2460533 |
| Kepler | kplr003328080 | 18 | 29 min | 65,268 | 2454954 to 2456424 |

## Kepler-1898 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 279 | folded (SNR 12.8) | — | 0.00724 +0.00047 −0.00047 | 88.70 +0.87 −1.03 | 0.301 +0.238 −0.200 | 13.38 +0.71 −0.65 | 2.564 +0.192 −0.234 | 52 +7 −7 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455690.87348 ± 0.00207, P 4.7656083 ± 0.0000232 d, 52.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1898 b folded, Kepler](figures/Kepler-1898_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1898 b subtracted; 106,651 points over 1849.77 d, white noise 6055 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46.8. Listed: 79.72291 d (24030 ppm, SNR 36.74, 2 transits); 74.9304 d (20350 ppm, SNR 36.29, 2 transits); 97.76444 d (18670 ppm, SNR 34.85, 2 transits); 68.43511 d (18670 ppm, SNR 34.85, 2 transits); 78.53186 d (20320 ppm, SNR 33.7, 2 transits); 87.566 d (20040 ppm, SNR 33.29, 3 transits); 76.797 d (25640 ppm, SNR 33.19, 2 transits); 95.6024 d (22040 ppm, SNR 33.17, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.72291 d | 24030 | 3.51 | 36.74 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 85.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 91.5σ; odd/even depths differ by 91.8σ (2307 and 189989 ppm): an eclipsing binary at 159.4458 d?) |
| 74.9304 d | 20350 | 4.51 | 36.29 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 87.6σ; another planet's transit or a gap's edge?)) |
| 97.76444 d | 18670 | 4.51 | 34.85 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 88.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 93.5σ; odd/even depths differ by 94.1σ (1796 and 170397 ppm): an eclipsing binary at 195.5289 d?) |
| 68.43511 d | 18670 | 4.51 | 34.85 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 88.6σ; another planet's transit or a gap's edge?)) |
| 78.53186 d | 20320 | 3.48 | 33.7 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 88.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 92.9σ; odd/even depths differ by 92.9σ (1939 and 190604 ppm): an eclipsing binary at 157.0637 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1898 b subtracted; 65,047 points over 1470.42 d, white noise 131 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.127029 d | 41.37 | 1.23 | 5.351 | 75 | candidate |
| 3.313187 d | 24.17 | 1.34 | 5.351 | 276 | candidate |
| 4.444117 d | 18.96 | 2.59 | 5.079 | 304 | candidate |
| 4.50155 d | 33.29 | 0.829 | 5.009 | 0 |  (0 transits with data) |
| 0.9326694 d | 14.98 | 0.852 | 4.996 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

