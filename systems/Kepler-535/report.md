# Kepler-535

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351192037 | 12 | 30 min, 10 min, 3 min, 2 min | 126,332 | 2458683 to 2460584 |
| Kepler | kplr011621223 | 17 | 29 min, 59 s | 91,078 | 2454965 to 2456424 |

## Kepler-535 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 83.5) | — | 0.01734 +0.00027 −0.00028 | 86.40 +0.42 −0.35 | 0.630 +0.035 −0.050 | 10.03 +0.44 −0.38 | 2.992 +0.032 −0.026 | 301 +9 −10 | ok, 260 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 285 transits folded at one period: T0 2455692.36535 ± 0.00255, P 4.9033167 ± 0.0000297 d, 300 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-535 b folded, Kepler](figures/Kepler-535_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-535 b subtracted; 125,706 points over 1900.97 d, white noise 8106 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Listed: 91.16179 d (24940 ppm, SNR 16.41, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.16179 d | 24940 | 1.02 | 16.41 | 3 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 12, -6.7σ; another planet's transit or a gap's edge?)) |
| 60.77453 d | 24940 | 1.02 | 16.41 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 18, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ (33595 and 21922 ppm): an eclipsing binary at 121.5491 d?; odd/even transits offset by -22.3 min (5.4σ): an eccentric eclipsing binary at 121.5491 d?) |
| 45.58358 d | 15710 | 1.45 | 13.27 | 5 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 39.7; odd/even depths differ by 8.9σ; odd/even depths differ by 7.8σ (-1335 and 21234 ppm): an eclipsing binary at 91.1672 d?) |
| 98.58874 d | 9739 | 5.19 | 11.99 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 49.28654 d | 7384 | 5.64 | 11.6 | 4 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 22, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (9089 and 3378 ppm): an eclipsing binary at 98.5731 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-535 b subtracted; 90,794 points over 1459.45 d, white noise 125.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.3361 d | 78.92 | 2.04 | 6.485 | 31 | alias (one transit deviates (epoch 28, 5.0σ; another planet's transit or a gap's edge?)) |
| 3.417293 d | 31.87 | 0.682 | 5.146 | 6 | alias |
| 1.147126 d | 19.89 | 0.578 | 5.114 | 18 | alias (odd/even transits offset by 12.9 min (3.2σ): an eccentric eclipsing binary at 2.2943 d?) |
| 3.649039 d | 24.2 | 1.22 | 5.077 | 170 | alias |
| 2.312163 d | 22.53 | 0.82 | 4.887 | 9 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
