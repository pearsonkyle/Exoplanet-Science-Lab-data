# Kepler-771

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121276933 | 7 | 2 min | 121,139 | 2459391 to 2460533 |
| Kepler | kplr002837111 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-771 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 18.5) | — | 0.01503 +0.00042 −0.00045 | 87.37 +0.50 −0.46 | 0.569 +0.063 −0.081 | 12.42 +0.69 −0.68 | 4.517 +0.100 −0.067 | 226 +13 −13 | ok, 155 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 166 transits folded at one period: T0 2455693.08017 ± 0.00395, P 8.7349025 ± 0.000082 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-771 b folded, Kepler](figures/Kepler-771_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-771 b subtracted; 120,617 points over 1142.48 d, white noise 21740 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Listed: 78.73364 d (29040 ppm, SNR 17.78, 2 transits); 62.97612 d (31140 ppm, SNR 17.23, 2 transits); 60.14762 d (30040 ppm, SNR 16.58, 3 transits); 97.26061 d (15980 ppm, SNR 10.85, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.73364 d | 29040 | 5.47 | 17.78 | 2 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 4, 3.3σ; another planet's transit or a gap's edge?)) |
| 62.97612 d | 31140 | 3.93 | 17.23 | 2 | candidate (single event: one transit carries 56% of the SNR²; odd/even depths differ by 3.6σ (41452 and 27213 ppm): an eclipsing binary at 125.9522 d?) |
| 75.20316 d | 23860 | 3.93 | 17 | 3 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 14, -7.5σ; another planet's transit or a gap's edge?)) |
| 60.14762 d | 30040 | 3.08 | 16.58 | 3 | threshold (single event: one transit carries 54% of the SNR²; odd/even transits offset by 101.5 min (4.7σ): an eccentric eclipsing binary at 120.2952 d?) |
| 42.9753 d | 17400 | 4.28 | 14.42 | 4 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 59.3) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-771 b subtracted; 64,561 points over 1459.45 d, white noise 342.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.51001 d | 281.8 | 2 | 6.344 | 20 | candidate |
| 3.718357 d | 50.32 | 3.18 | 6.154 | 356 | candidate |
| 5.49139 d | 104.2 | 0.832 | 5.408 | 0 |  (0 transits with data) |
| 2.870552 d | 91.89 | 0.556 | 5.33 | 0 |  (0 transits with data) |
| 7.082356 d | 110.2 | 0.906 | 5.24 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

