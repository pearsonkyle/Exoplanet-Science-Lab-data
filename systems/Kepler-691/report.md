# Kepler-691

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121787669 | 8 | 10 min, 3 min, 2 min | 72,246 | 2459391 to 2460533 |
| Kepler | kplr004913852 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-691 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 5.35) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 52.4) | — | 0.03684 +0.00090 −0.00090 | 88.28 +0.21 −0.21 | 0.645 +0.045 −0.055 | 21.47 +1.03 −1.00 | 2.349 +0.039 −0.041 | 1357 +67 −65 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455690.94650 ± 0.00191, P 8.1143706 ± 0.0000368 d, 1300 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-691 b folded, Kepler](figures/Kepler-691_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-691 b subtracted; 71,850 points over 1142.49 d, white noise 28780 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.85154 d | 31320 | 3.55 | 8.379 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (42628 and 12244 ppm): an eclipsing binary at 137.7031 d?) |
| 76.029 d | 43550 | 2.76 | 8.282 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 67.56128 d | 37630 | 3.56 | 8.035 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 91.80615 d | 24950 | 4.21 | 7.691 | 3 | candidate (one transit deviates (epoch 0, -3.1σ; another planet's transit or a gap's edge?)) |
| 80.94234 d | 46910 | 1.79 | 7.565 | 2 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-691 b subtracted; 64,584 points over 1459.45 d, white noise 596 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.576032 d | 106.2 | 1.67 | 6.572 | 501 | candidate (one transit deviates (epoch 16, -4.7σ; another planet's transit or a gap's edge?)) |
| 3.936543 d | 300.9 | 0.31 | 6.493 | 0 |  (0 transits with data) |
| 0.6490259 d | 76.06 | 0.65 | 5.877 | 0 |  (0 transits with data) |
| 1.617757 d | 175.7 | 0.304 | 5.866 | 0 |  (0 transits with data) |
| 1.947097 d | 182.3 | 0.323 | 5.719 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

