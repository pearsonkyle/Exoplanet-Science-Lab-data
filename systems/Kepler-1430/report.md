# Kepler-1430

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159105397 | 3 | 2 min | 48,699 | 2460480 to 2460559 |
| Kepler | kplr007676423 | 9 | 29 min | 33,444 | 2454965 to 2456424 |

## Kepler-1430 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | folded (SNR 14.7) | — | 0.01536 +0.00205 −0.00226 | 87.71 +1.54 −1.28 | 0.390 +0.211 −0.260 | 9.74 +0.48 −0.45 | 1.783 +0.169 −0.202 | 236 +67 −64 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 302 transits folded at one period: T0 2455694.92433 ± 0.0015, P 2.4605141 ± 0.00000877 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1430 b folded, Kepler](figures/Kepler-1430_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1430 b subtracted; 48,430 points over 79.318 d, white noise 34670 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.82353 d | 17450 | 2.58 | 7.277 | 3 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (4998 and 27739 ppm): an eclipsing binary at 57.6471 d?) |
| 19.39244 d | 11110 | 4.16 | 7.216 | 4 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?)) |
| 20.68701 d | 15230 | 1.8 | 6.399 | 4 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 14.29341 d | 11860 | 2.32 | 6.388 | 6 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?)) |
| 6.452577 d | 5391 | 4.21 | 5.649 | 11 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1430 b subtracted; 33,333 points over 1459.45 d, white noise 435.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.51934 d | 395.7 | 1.43 | 6.643 | 17 | candidate |
| 31.86869 d | 248.8 | 3.01 | 5.968 | 22 | candidate |
| 0.9011543 d | 124.1 | 0.319 | 5.712 | 0 |  (0 transits with data) |
| 1.143796 d | 166.2 | 0.219 | 5.572 | 0 |  (0 transits with data) |
| 2.703072 d | 97.28 | 1.44 | 5.503 | 234 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

