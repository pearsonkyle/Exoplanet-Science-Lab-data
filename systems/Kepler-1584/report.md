# Kepler-1584

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158556108 | 2 | 2 min | 29,864 | 2460480 to 2460533 |
| Kepler | kplr007596240 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1584 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 10.3) | — | 0.01287 +0.00061 −0.00067 | 87.89 +0.26 −0.22 | 0.748 +0.039 −0.057 | 20.23 +1.21 −1.04 | 3.436 +0.219 −0.123 | 166 +16 −17 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 109 transits folded at one period: T0 2455688.43100 ± 0.00353, P 13.3997876 ± 0.000112 d, 129 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1584 b folded, Kepler](figures/Kepler-1584_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1584 b subtracted; 29,652 points over 53.2489 d, white noise 21030 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.82693 d | 14980 | 1.58 | 6.909 | 3 | candidate (single event: one transit carries 76% of the SNR²) |
| 9.123827 d | 7743 | 2.77 | 6.013 | 6 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 5, 3.8σ; another planet's transit or a gap's edge?)) |
| 11.80326 d | 8643 | 2.26 | 5.991 | 5 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 4, 3.7σ; another planet's transit or a gap's edge?)) |
| 7.832709 d | 9605 | 1.26 | 5.959 | 7 | candidate (single event: one transit carries 72% of the SNR²) |
| 10.84506 d | 7387 | 3.46 | 5.86 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (3064 and 11774 ppm): an eclipsing binary at 21.6901 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1584 b subtracted; 64,558 points over 1459.45 d, white noise 290.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.49518 d | 160.6 | 2.59 | 5.633 | 26 | candidate |
| 12.3071 d | 73.41 | 2.5 | 5.229 | 110 | candidate |
| 2.417735 d | 86.07 | 0.36 | 5.206 | 0 |  (0 transits with data) |
| 11.44208 d | 99.91 | 1.22 | 5.153 | 59 | candidate |
| 11.88832 d | 112.1 | 0.964 | 5.1 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

