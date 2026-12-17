# Kepler-583

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123415040 | 3 | 2 min | 48,736 | 2460313 to 2460533 |
| Kepler | kplr006838050 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-583 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 42.3) | — | 0.02165 +0.00048 −0.00042 | 88.96 +0.65 −0.54 | 0.264 +0.123 −0.163 | 14.52 +0.44 −0.56 | 3.377 +0.054 −0.056 | 469 +21 −18 | ok, 203 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 223 transits folded at one period: T0 2455695.97981 ± 0.00281, P 6.5100405 ± 0.0000435 d, 489 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-583 b folded, Kepler](figures/Kepler-583_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-583 b subtracted; 48,415 points over 220.278 d, white noise 16400 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.55066 d | 9844 | 0.651 | 6.048 | 7 | candidate |
| 1.649565 d | 3895 | 0.665 | 5.85 | 41 | candidate |
| 5.275289 d | 7107 | 0.624 | 5.829 | 13 | candidate |
| 18.63457 d | 5379 | 2.43 | 5.38 | 5 | candidate (single event: one transit carries 63% of the SNR²) |
| 9.310815 d | 2771 | 5.14 | 5.057 | 8 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-583 b subtracted; 64,579 points over 1459.45 d, white noise 382.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.7175 d | 351.5 | 2.99 | 7.473 | 14 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 13.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (249 and 546 ppm): an eclipsing binary at 183.4350 d?) |
| 77.11539 d | 337.4 | 2.39 | 6.754 | 15 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.2σ (164 and 487 ppm): an eclipsing binary at 154.2308 d?) |
| 49.93291 d | 248.3 | 2.36 | 6.286 | 25 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 14.0σ; another planet's transit or a gap's edge?)) |
| 50.57348 d | 252.4 | 2.08 | 6.212 | 26 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 13.5σ; another planet's transit or a gap's edge?)) |
| 2.576646 d | 86.6 | 0.712 | 5.611 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

