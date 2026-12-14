# Kepler-1193

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298897851 | 16 | 30 min, 10 min, 3 min, 2 min | 137,255 | 2458683 to 2460584 |
| Kepler | kplr012401863 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1193 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 137 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 477 | folded (SNR 24) | — | 0.00968 +0.00048 −0.00039 | 85.98 +2.27 −1.89 | 0.528 +0.154 −0.270 | 7.55 +0.98 −0.96 | 2.464 +0.103 −0.059 | 94 +10 −7 | ok, 380 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 513 transits folded at one period: T0 2455689.98722 ± 0.00196, P 2.8326562 ± 0.0000131 d, 97.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1193 b folded, Kepler](figures/Kepler-1193_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1193 b subtracted; 136,457 points over 1900.97 d, white noise 5255 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.52812 d | 258400 | 2.05 | 146 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -95.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 126.8σ; odd/even depths differ by 152.0σ (459077 and 16428 ppm): an eclipsing binary at 163.0562 d?; odd/even transits offset by -56.2 min (43.3σ): an eccentric eclipsing binary at 163.0562 d?) |
| 92.97989 d | 49960 | 3.67 | 76.43 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 174.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 188.5σ; odd/even depths differ by 200.1σ (365155 and 816 ppm): an eclipsing binary at 185.9598 d?) |
| 83.24098 d | 36920 | 3.09 | 65.05 | 4 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 13408.0; odd/even depths differ by 108.7σ; odd/even depths differ by 108.8σ (143780 and 1380 ppm): an eclipsing binary at 166.4820 d?) |
| 91.14026 d | 32250 | 3.98 | 64.16 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 181.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 190.5σ; odd/even depths differ by 196.6σ (345777 and 1985 ppm): an eclipsing binary at 182.2805 d?) |
| 53.67906 d | 15080 | 3.18 | 41.1 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 201.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.3σ; odd/even depths differ by 42.7σ (32198 and 383 ppm): an eclipsing binary at 107.3581 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1193 b subtracted; 65,057 points over 1470.42 d, white noise 165 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.80186 d | 92.37 | 2.02 | 6.385 | 41 | candidate |
| 22.00735 d | 52.96 | 3.26 | 5.753 | 64 | candidate |
| 1.899981 d | 29.14 | 0.885 | 5.521 | 0 |  (0 transits with data) |
| 1.066431 d | 28.55 | 0.51 | 5.483 | 0 |  (0 transits with data) |
| 3.061885 d | 33.33 | 0.999 | 5.263 | 12 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

