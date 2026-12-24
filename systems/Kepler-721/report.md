# Kepler-721

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164726831 | 2 | 2 min | 34,953 | 2460507 to 2460559 |
| Kepler | kplr008414716 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-721 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |
| Kepler | 244 | folded (SNR 68.7) | — | 0.02906 +0.00046 −0.00046 | 89.51 +0.35 −0.51 | 0.121 +0.118 −0.087 | 14.00 +0.32 −0.36 | 2.989 +0.071 −0.049 | 845 +27 −26 | ok, 242 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 269 transits folded at one period: T0 2455694.90664 ± 0.00246, P 5.3920280 ± 0.0000315 d, 965 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-721 b folded, Kepler](figures/Kepler-721_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-721 b subtracted; 34,798 points over 52.6534 d, white noise 31800 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.1. Listed: 17.47033 d (57400 ppm, SNR 8.486, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.47033 d | 57400 | 0.522 | 8.486 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 2, 4.6σ; another planet's transit or a gap's edge?)) |
| 20.2694 d | 59820 | 0.466 | 8.382 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.2σ (112949 and 23768 ppm): an eclipsing binary at 40.5388 d?) |
| 18.0907 d | 43520 | 0.486 | 7.746 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 2, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (13355 and 60855 ppm): an eclipsing binary at 36.1814 d?) |
| 7.477362 d | 25570 | 0.479 | 6.726 | 7 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 4, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.1σ (13635 and 37805 ppm): an eclipsing binary at 14.9547 d?) |
| 2.990052 d | 17610 | 0.382 | 6.468 | 17 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-721 b subtracted; 64,583 points over 1459.45 d, white noise 461.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.191261 d | 144.6 | 0.461 | 5.529 | 0 |  (0 transits with data) |
| 3.496473 d | 115.3 | 0.766 | 5.423 | 0 |  (0 transits with data) |
| 2.134893 d | 117.6 | 0.444 | 5.359 | 0 |  (0 transits with data) |
| 3.86017 d | 97.49 | 1.19 | 5.345 | 134 | candidate |
| 2.795749 d | 98.16 | 0.838 | 5.312 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
