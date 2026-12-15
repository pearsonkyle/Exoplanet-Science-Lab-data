# Kepler-1493

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121656582 | 6 | 30 min, 10 min, 2 min | 62,722 | 2458683 to 2460533 |
| Kepler | kplr003433668 | 18 | 29 min | 65,268 | 2454954 to 2456424 |

## Kepler-1493 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 8.89) | — | 0.00824 +0.00062 −0.00062 | 88.47 +0.88 −0.82 | 0.583 +0.162 −0.301 | 21.64 +3.32 −3.54 | 4.355 +0.299 −0.258 | 68 +11 −10 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455682.74618 ± 0.00373, P 15.0217465 ± 0.000132 d, 78.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1493 b folded, Kepler](figures/Kepler-1493_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1493 b subtracted; 62,368 points over 1849.77 d, white noise 7377 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 26.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.68538 d | 54220 | 5.2 | 61.91 | 2 | threshold (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 12.8σ; another planet's transit or a gap's edge?)) |
| 80.24676 d | 54790 | 4.78 | 60.93 | 2 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 11.4σ (48210 and 70581 ppm): an eclipsing binary at 160.4935 d?; odd/even transits offset by -13.5 min (4.7σ): an eccentric eclipsing binary at 160.4935 d?) |
| 56.67738 d | 55180 | 4.41 | 56.87 | 3 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 104.7; odd/even depths differ by 12.9σ; odd/even depths differ by 14.3σ (49378 and 81165 ppm): an eclipsing binary at 113.3548 d?; odd/even transits offset by 37.4 min (33.2σ): an eccentric eclipsing binary at 113.3548 d?) |
| 90.2776 d | 30050 | 4.78 | 45.57 | 3 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 881.9) |
| 60.18507 d | 30050 | 4.78 | 45.57 | 3 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 881.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1493 b subtracted; 64,979 points over 1470.42 d, white noise 124.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.58026 d | 172.9 | 15.3 | 12.95 | 12 | residue (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 14.2; odd/even depths differ by 8.7σ; odd/even depths differ by 8.4σ (283 and 58 ppm): an eclipsing binary at 195.1605 d?) |
| 52.56657 d | 104.7 | 10 | 9.332 | 26 | residue (inconsistent depths: χ²/dof 8.1; odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (187 and 28 ppm): an eclipsing binary at 105.1331 d?) |
| 65.0517 d | 85.88 | 16.8 | 9.058 | 21 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 13.2; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (115 and 53 ppm): an eclipsing binary at 130.1034 d?) |
| 8.753783 d | 23.92 | 28.7 | 8.898 | 159 | candidate (inconsistent depths: χ²/dof 3.3) |
| 61.92445 d | 109.6 | 10.7 | 8.697 | 19 | candidate (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 11.8; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (153 and 73 ppm): an eclipsing binary at 123.8489 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

