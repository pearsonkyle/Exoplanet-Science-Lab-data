# Kepler-1568

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158984590 | 5 | 2 min | 79,448 | 2460313 to 2460559 |
| Kepler | kplr010593535 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1568 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.94) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 9.31) | — | 0.00851 +0.00044 −0.00040 | 89.70 +0.20 −0.30 | 0.134 +0.130 −0.092 | 25.70 +0.88 −0.81 | 6.163 +0.217 −0.204 | 72 +8 −7 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455700.28743 ± 0.00721, P 20.9254827 ± 0.000358 d, 64.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1568 b folded, Kepler](figures/Kepler-1568_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1568 b subtracted; 78,973 points over 246.343 d, white noise 9645 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.89951 d | 10980 | 2.51 | 12.29 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 8.4σ (5222 and 21171 ppm): an eclipsing binary at 135.7990 d?) |
| 43.24677 d | 9545 | 2.11 | 11.52 | 3 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 52.1; odd/even depths differ by 9.4σ; odd/even depths differ by 9.2σ (600 and 16068 ppm): an eclipsing binary at 86.4935 d?) |
| 64.20933 d | 11620 | 1.95 | 11.39 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (4444 and 21223 ppm): an eclipsing binary at 128.4187 d?) |
| 69.29952 d | 10930 | 2.11 | 11.26 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.6σ (3914 and 21153 ppm): an eclipsing binary at 138.5990 d?) |
| 57.64798 d | 9582 | 1.92 | 11.19 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1568 b subtracted; 64,565 points over 1459.45 d, white noise 178.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.567481 d | 53.47 | 0.672 | 5.964 | 0 |  (0 transits with data) |
| 8.656949 d | 94.14 | 0.495 | 5.856 | 0 |  (0 transits with data) |
| 34.75627 d | 63.76 | 4.08 | 5.683 | 39 | candidate |
| 11.00101 d | 47.95 | 1.99 | 5.284 | 120 | candidate |
| 2.282996 d | 32.43 | 0.889 | 5.239 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

