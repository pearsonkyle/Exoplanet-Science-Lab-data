# Kepler-1421

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399826842 | 10 | 30 min, 2 min | 151,112 | 2458683 to 2460559 |
| Kepler | kplr011019987 | 15 | 29 min | 51,971 | 2454954 to 2456424 |

## Kepler-1421 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 9.91) | — | 0.00625 +0.00013 −0.00006 | 87.06 +0.85 −0.68 | 0.502 +0.106 −0.142 | 9.77 +0.42 −0.40 | 4.725 +0.312 −0.336 | 39 +2 −1 | ok, 155 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455690.39615 ± 0.00496, P 6.9131717 ± 0.0000808 d, 29 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1421 b folded, Kepler](figures/Kepler-1421_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1421 b subtracted; 150,425 points over 1875.84 d, white noise 3908 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.54508 d | 2522 | 5.15 | 7.765 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 74.87918 d | 1815 | 5.08 | 7.517 | 4 | candidate |
| 86.50842 d | 2512 | 2.23 | 7.388 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 84.73413 d | 1574 | 4.74 | 6.933 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 54.44339 d | 1400 | 5.18 | 6.81 | 4 | candidate (one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1421 b subtracted; 51,791 points over 1470.42 d, white noise 96.24 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.362156 d | 17.65 | 4.97 | 7.837 | 246 | threshold |
| 59.7502 d | 77.74 | 3.12 | 7.416 | 19 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 10.4σ; another planet's transit or a gap's edge?)) |
| 64.27698 d | 76.32 | 3.2 | 7.278 | 18 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.6σ (48 and 123 ppm): an eclipsing binary at 128.5540 d?) |
| 66.40686 d | 53.12 | 5.97 | 6.746 | 17 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 10.1σ; another planet's transit or a gap's edge?)) |
| 4.894681 d | 14.32 | 5.88 | 6.55 | 216 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

