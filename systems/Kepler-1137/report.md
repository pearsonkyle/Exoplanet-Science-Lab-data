# Kepler-1137

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399913391 | 13 | 30 min, 10 min, 2 min | 101,583 | 2458683 to 2460559 |
| Kepler | kplr011075429 | 15 | 29 min | 51,970 | 2454954 to 2456424 |

## Kepler-1137 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 14.2) | — | 0.01246 +0.00088 −0.00078 | 88.05 +0.81 −0.86 | 0.796 +0.088 −0.194 | 23.30 +7.14 −5.29 | 4.941 +0.193 −0.213 | 155 +23 −19 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455689.70650 ± 0.00407, P 23.9209540 ± 0.00023 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1137 b folded, Kepler](figures/Kepler-1137_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1137 b subtracted; 100,978 points over 1875.84 d, white noise 3190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.98093 d | 85970 | 0.502 | 46.41 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 54.4σ; another planet's transit or a gap's edge?)) |
| 98.99133 d | 85420 | 0.502 | 45.56 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 58.0σ; another planet's transit or a gap's edge?)) |
| 87.21382 d | 76690 | 0.502 | 42.96 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 63.3σ; another planet's transit or a gap's edge?)) |
| 94.44468 d | 65220 | 0.502 | 40 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 64.5σ; another planet's transit or a gap's edge?)) |
| 74.81534 d | 64750 | 0.502 | 39.24 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 62.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 73.7σ; odd/even depths differ by 81.3σ (311313 and 3515 ppm): an eclipsing binary at 149.6307 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1137 b subtracted; 51,803 points over 1470.42 d, white noise 97.19 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.969847 d | 26.65 | 10.7 | 11.75 | 367 | threshold |
| 5.939934 d | 32.01 | 9.6 | 9.479 | 183 | alias |
| 8.909943 d | 31.58 | 11.8 | 8.486 | 123 | alias |
| 11.88125 d | 41.43 | 7.86 | 7.974 | 94 | alias |
| 1.485141 d | 12.75 | 8.54 | 7.095 | 732 | alias (odd/even depths differ by 7.6σ; odd/even depths differ by 7.9σ (-0 and 28 ppm): an eclipsing binary at 2.9703 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

