# Kepler-571

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243271972 | 5 | 2 min | 79,268 | 2460313 to 2460559 |
| Kepler | kplr011497977 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-571 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 4.8) | — | — | — | — | — | — | — | not run |
| Kepler | 216 | folded (SNR 79) | — | 0.02483 +0.00033 −0.00027 | 89.60 +0.26 −0.43 | 0.084 +0.092 −0.056 | 12.22 +0.17 −0.17 | 3.060 +0.034 −0.037 | 616 +17 −13 | ok, 213 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455692.45698 ± 0.0026, P 4.7986020 ± 0.0000296 d, 708 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-571 b folded, Kepler](figures/Kepler-571_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-571 b subtracted; 78,794 points over 246.34 d, white noise 18250 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.8908 d | 6995 | 4.03 | 7.726 | 4 | alias (single event: one transit carries 66% of the SNR²) |
| 15.7273 d | 5596 | 5.59 | 7.238 | 5 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 11, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.4σ (7665 and 2633 ppm): an eclipsing binary at 31.4546 d?) |
| 19.27898 d | 4783 | 5.3 | 6.844 | 5 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 8, 5.3σ; another planet's transit or a gap's edge?)) |
| 33.1001 d | 7639 | 5.02 | 6.625 | 4 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.8σ (11780 and 2823 ppm): an eclipsing binary at 66.2002 d?) |
| 64.2297 d | 7158 | 5.02 | 6.3 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-571 b subtracted; 51,300 points over 1459.45 d, white noise 287.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.30954 d | 168.5 | 1.72 | 5.895 | 36 | candidate |
| 3.092479 d | 72.55 | 0.813 | 5.35 | 0 |  (0 transits with data) |
| 1.742718 d | 85.91 | 0.325 | 5.305 | 0 |  (0 transits with data) |
| 2.790164 d | 81.83 | 0.55 | 5.224 | 0 |  (0 transits with data) |
| 1.427556 d | 59.59 | 0.481 | 4.982 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

