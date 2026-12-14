# Kepler-1264

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159177065 | 5 | 2 min | 81,493 | 2460313 to 2460559 |
| Kepler | kplr008947520 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1264 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 116 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 1373 | folded (SNR 16.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1479 transits folded at one period: T0 2455693.81067 ± 0.00106, P 0.9685283 ± 0.00000245 d, 98.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1264 b subtracted; 81,022 points over 246.344 d, white noise 13470 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.18344 d | 8428 | 1.81 | 5.55 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 20.01613 d | 5397 | 1.32 | 5.44 | 7 | candidate |
| 9.364788 d | 2772 | 2.31 | 5.023 | 13 | candidate |
| 2.609953 d | 2342 | 0.821 | 4.894 | 42 | candidate |
| 2.876279 d | 2575 | 0.75 | 4.893 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1264 b subtracted; 64,586 points over 1459.45 d, white noise 253.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.81238 d | 284.4 | 3.35 | 7.595 | 16 | residue (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 15.1; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (60 and 486 ppm): an eclipsing binary at 165.6248 d?) |
| 81.35117 d | 207.9 | 5.19 | 7.544 | 17 | residue (odd/even transits offset by -113.9 min (4.0σ): an eccentric eclipsing binary at 162.7023 d?) |
| 99.74159 d | 252.9 | 4.54 | 7.526 | 14 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (91 and 386 ppm): an eclipsing binary at 199.4832 d?) |
| 75.25011 d | 146.8 | 7.54 | 7.084 | 17 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 16.3σ; another planet's transit or a gap's edge?)) |
| 66.52111 d | 205.9 | 3.9 | 7.035 | 22 | residue (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 13.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

