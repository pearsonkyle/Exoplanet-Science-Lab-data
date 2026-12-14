# Kepler-1144

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159226202 | 3 | 2 min | 46,420 | 2460480 to 2460559 |
| Kepler | kplr010203349 | 14 | 29 min | 54,963 | 2455185 to 2456424 |

## Kepler-1144 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 23.4) | — | 0.01929 +0.00078 −0.00074 | 88.94 +0.51 −0.40 | 0.555 +0.126 −0.228 | 30.05 +3.61 −3.30 | 3.717 +0.148 −0.126 | 372 +31 −28 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455796.69051 ± 0.00317, P 17.1464722 ± 0.000152 d, 351 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1144 b folded, Kepler](figures/Kepler-1144_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1144 b subtracted; 46,161 points over 79.3182 d, white noise 18780 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.61515 d | 33800 | 0.525 | 9.35 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (57693 and 13468 ppm): an eclipsing binary at 37.2303 d?) |
| 21.35524 d | 30950 | 0.467 | 9.151 | 3 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 2, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (11612 and 45425 ppm): an eclipsing binary at 42.7105 d?) |
| 13.43928 d | 23900 | 0.527 | 7.996 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 4, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (8547 and 57525 ppm): an eclipsing binary at 26.8786 d?) |
| 9.854533 d | 17080 | 0.461 | 7.644 | 7 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (9452 and 28734 ppm): an eclipsing binary at 19.7091 d?) |
| 12.31984 d | 15840 | 0.771 | 7.502 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 5, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.2σ (33229 and 6204 ppm): an eclipsing binary at 24.6397 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1144 b subtracted; 54,756 points over 1238.54 d, white noise 297.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.35374 d | 152.3 | 0.936 | 6.052 | 0 |  (0 transits with data) |
| 6.649605 d | 112.3 | 0.761 | 5.437 | 0 |  (0 transits with data) |
| 8.034066 d | 115.3 | 0.8 | 5.313 | 0 |  (0 transits with data) |
| 1.235368 d | 55.69 | 0.473 | 5 | 0 |  (0 transits with data) |
| 12.07062 d | 105.7 | 1.24 | 4.896 | 47 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

