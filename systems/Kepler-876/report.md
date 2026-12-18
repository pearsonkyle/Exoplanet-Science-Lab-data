# Kepler-876

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164529393 | 3 | 2 min | 46,578 | 2460313 to 2460533 |
| Kepler | kplr007663405 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-876 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 262 | folded (SNR 16.5) | — | 0.01592 +0.00064 −0.00059 | 88.53 +0.83 −0.62 | 0.362 +0.131 −0.198 | 13.94 +0.63 −0.61 | 2.670 +0.093 −0.105 | 254 +21 −18 | ok, 261 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 282 transits folded at one period: T0 2455692.18761 ± 0.00218, P 5.1443707 ± 0.0000266 d, 242 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-876 b folded, Kepler](figures/Kepler-876_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-876 b subtracted; 46,288 points over 220.278 d, white noise 29620 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.71. Listed: 26.25853 d (24050 ppm, SNR 9.218, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.91308 d | 25150 | 2.83 | 9.599 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 5, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (37263 and 14586 ppm): an eclipsing binary at 57.8262 d?) |
| 31.72449 d | 24930 | 2.59 | 9.473 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 5, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (38383 and 14387 ppm): an eclipsing binary at 63.4490 d?) |
| 26.25853 d | 24050 | 2.86 | 9.218 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 6, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (12230 and 37136 ppm): an eclipsing binary at 52.5171 d?) |
| 39.65865 d | 18370 | 2.81 | 8.844 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 4, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (7611 and 23958 ppm): an eclipsing binary at 79.3173 d?) |
| 19.34292 d | 13290 | 3.72 | 8.348 | 4 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 8, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-876 b subtracted; 64,587 points over 1459.45 d, white noise 475.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.13413 d | 313.7 | 4.19 | 8.391 | 24 | threshold |
| 28.56634 d | 172.6 | 4.28 | 6.65 | 48 | alias (odd/even depths differ by 4.7σ; odd/even depths differ by 4.9σ (53 and 307 ppm): an eclipsing binary at 57.1327 d?) |
| 51.14613 d | 273.6 | 2.78 | 6.056 | 26 | alias |
| 0.5518223 d | 64.72 | 0.366 | 5.119 | 0 |  (0 transits with data) |
| 2.876413 d | 81.9 | 1.16 | 5.091 | 166 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

