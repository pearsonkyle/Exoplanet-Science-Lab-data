# Kepler-794

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121467823 | 6 | 30 min, 10 min, 2 min | 61,886 | 2458683 to 2460533 |
| Kepler | kplr003839488 | 17 | 29 min, 59 s | 103,873 | 2454954 to 2456424 |

## Kepler-794 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 30.9) | — | 0.01435 +0.00031 −0.00029 | 86.94 +0.25 −0.29 | 0.735 +0.031 −0.032 | 13.76 +0.61 −0.67 | 4.329 +0.068 −0.052 | 206 +9 −8 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455690.89577 ± 0.00371, P 11.1312694 ± 0.0000973 d, 173 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-794 b folded, Kepler](figures/Kepler-794_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-794 b subtracted; 61,549 points over 1849.77 d, white noise 4703 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 38.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.28372 d | 186800 | 2.7 | 97.34 | 1 | residue (1 transit with data; odd/even depths differ by 41.2σ (8674 and 186834 ppm): an eclipsing binary at 190.5674 d?) |
| 76.67307 d | 168200 | 0.795 | 93.89 | 1 | residue (1 transit with data) |
| 57.5048 d | 168200 | 0.795 | 93.89 | 1 | residue (1 transit with data) |
| 86.25618 d | 103000 | 1.76 | 81.08 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 45.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.0σ (9277 and 103832 ppm): an eclipsing binary at 172.5124 d?) |
| 40.5919 d | 98330 | 0.795 | 73.02 | 2 | residue (one transit deviates (epoch 17, 31.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 42.3σ; odd/even depths differ by 18.1σ (131689 and 81060 ppm): an eclipsing binary at 81.1838 d?; odd/even transits offset by 5.4 min (22.3σ): an eccentric eclipsing binary at 81.1838 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-794 b subtracted; 103,558 points over 1470.42 d, white noise 151.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9467922 d | 10.61 | 5.76 | 7.742 | 1365 | threshold |
| 72.9007 d | 106.6 | 4.22 | 7.469 | 18 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 17, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 2.840439 d | 19.67 | 3.97 | 6.794 | 446 | alias (one transit deviates (epoch 457, 11.7σ; another planet's transit or a gap's edge?)) |
| 1.893621 d | 14.22 | 4.89 | 6.717 | 682 | alias (one transit deviates (epoch 685, 12.6σ; another planet's transit or a gap's edge?)) |
| 13.25488 d | 38.91 | 4.05 | 6.415 | 101 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 97, 11.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

