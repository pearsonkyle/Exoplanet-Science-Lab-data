# Kepler-1965

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137635841 | 9 | 30 min, 10 min, 2 min | 88,143 | 2458683 to 2460559 |
| Kepler | kplr002857607 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1965 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 7.76) | — | 0.00960 +0.00059 −0.00071 | 89.54 +0.24 −0.16 | 0.435 +0.127 −0.222 | 54.25 +2.49 −2.66 | 5.344 +0.358 −0.301 | 92 +12 −13 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455691.73816 ± 0.00699, P 41.8679010 ± 0.000695 d, 88 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1965 b folded, Kepler](figures/Kepler-1965_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1965 b subtracted; 87,680 points over 1875.84 d, white noise 8984 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.17614 d | 100700 | 2.32 | 36.05 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.6σ; another planet's transit or a gap's edge?)) |
| 98.4184 d | 95750 | 1.35 | 30.03 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 18.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 28.2σ (11187 and 179934 ppm): an eclipsing binary at 196.8368 d?) |
| 81.29212 d | 44420 | 2.32 | 24.22 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.5σ; odd/even depths differ by 39.6σ (2025 and 169375 ppm): an eclipsing binary at 162.5842 d?) |
| 92.95032 d | 38920 | 2.32 | 23.65 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 35.1σ; another planet's transit or a gap's edge?)) |
| 99.5784 d | 34920 | 2.32 | 22.88 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 36.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.2σ; odd/even depths differ by 40.8σ (5647 and 169637 ppm): an eclipsing binary at 199.1568 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1965 b subtracted; 64,584 points over 1459.45 d, white noise 183 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.53597 d | 108.2 | 1.28 | 5.881 | 28 | candidate |
| 2.333888 d | 53.22 | 0.427 | 5.799 | 0 |  (0 transits with data) |
| 21.39219 d | 90.9 | 1.33 | 5.798 | 48 | candidate |
| 39.33787 d | 126.9 | 1.32 | 5.684 | 22 | unstable |
| 8.574506 d | 70.82 | 0.798 | 5.533 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

