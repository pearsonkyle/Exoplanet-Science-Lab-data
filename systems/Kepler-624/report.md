# Kepler-624

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138972811 | 7 | 30 min, 2 min | 112,498 | 2458683 to 2460559 |
| Kepler | kplr004478168 | 14 | 29 min, 59 s | 73,951 | 2454954 to 2456424 |

## Kepler-624 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 46) | — | 0.01868 +0.00030 −0.00031 | 88.21 +0.17 −0.17 | 0.660 +0.034 −0.040 | 21.15 +0.84 −0.83 | 4.098 +0.050 −0.047 | 349 +11 −11 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455690.78605 ± 0.00351, P 14.5864911 ± 0.00012 d, 326 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-624 b folded, Kepler](figures/Kepler-624_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-624 b subtracted; 112,139 points over 1875.84 d, white noise 8228 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.2. Listed: 96.43869 d (105500 ppm, SNR 47.88, 2 transits); 63.18397 d (105500 ppm, SNR 47.88, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.6486 d | 225300 | 3.51 | 74.16 | 1 | alias (1 transit with data; odd/even depths differ by 25.9σ (7765 and 226153 ppm): an eclipsing binary at 165.2972 d?) |
| 75.75867 d | 223500 | 3.51 | 73.99 | 1 | alias (1 transit with data) |
| 95.69516 d | 230400 | 3.23 | 73.84 | 1 | threshold (1 transit with data; odd/even depths differ by 56.8σ (9135 and 231408 ppm): an eclipsing binary at 191.3903 d?; odd/even transits offset by -70.6 min (7.2σ): an eccentric eclipsing binary at 191.3903 d?) |
| 96.43869 d | 105500 | 6.05 | 47.88 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, -9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 29.0σ (10138 and 110598 ppm): an eclipsing binary at 192.8774 d?) |
| 63.18397 d | 105500 | 6.05 | 47.88 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, -9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 29.0σ (10138 and 110597 ppm): an eclipsing binary at 126.3679 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-624 b subtracted; 73,698 points over 1470.42 d, white noise 147.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.19. Listed: 8.029296 d (61.72 ppm, SNR 9.644, 125 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.029296 d | 61.72 | 2.77 | 9.644 | 125 | threshold |
| 4.014662 d | 31.52 | 3.59 | 7.924 | 248 | alias (odd/even depths differ by 5.6σ; odd/even depths differ by 5.0σ (53 and 14 ppm): an eclipsing binary at 8.0293 d?) |
| 16.05878 d | 54.74 | 4.12 | 7.546 | 63 | alias |
| 24.08761 d | 75.56 | 2.73 | 6.778 | 42 | alias |
| 2.007324 d | 18.7 | 3.46 | 6.48 | 488 | alias (odd/even depths differ by 4.5σ; odd/even depths differ by 3.6σ (11 and 32 ppm): an eclipsing binary at 4.0146 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
