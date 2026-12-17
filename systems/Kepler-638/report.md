# Kepler-638

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120420633 | 8 | 30 min, 2 min | 107,021 | 2458683 to 2460533 |
| Kepler | kplr006267535 | 17 | 29 min, 59 s | 260,468 | 2454954 to 2456391 |

## Kepler-638 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 160 | folded (SNR 48) | — | 0.01341 +0.00028 −0.00030 | 85.74 +1.00 −0.85 | 0.461 +0.070 −0.093 | 6.21 +0.26 −0.26 | 6.798 +0.120 −0.107 | 180 +8 −8 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455672.35566 ± 0.00602, P 6.0797164 ± 0.0000883 d, 173 ppm in the fold.

Kepler fit: 80 of 160 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-638 b folded, Kepler](figures/Kepler-638_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-638 b subtracted; 106,572 points over 1849.77 d, white noise 6516 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.62. Listed: 85.41625 d (10200 ppm, SNR 11.43, 2 transits); 48.85269 d (5583 ppm, SNR 8.848, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.34932 d | 10200 | 2.03 | 11.7 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.5σ; odd/even depths differ by 10.5σ (23384 and 3853 ppm): an eclipsing binary at 172.6986 d?) |
| 88.68886 d | 10030 | 1.87 | 11.54 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.5σ; odd/even depths differ by 10.6σ (23829 and 3992 ppm): an eclipsing binary at 177.3777 d?) |
| 85.41625 d | 10200 | 1.73 | 11.43 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.7σ (24401 and 3847 ppm): an eclipsing binary at 170.8325 d?) |
| 90.42367 d | 6126 | 5.14 | 11.42 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, 8.4σ; another planet's transit or a gap's edge?)) |
| 97.7021 d | 9400 | 2.03 | 11.39 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 9.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-638 b subtracted; 259,723 points over 1437.38 d, white noise 154.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.41122 d | 62.53 | 4.35 | 5.237 | 23 | alias |
| 29.56257 d | 68.35 | 2.96 | 4.964 | 27 | alias |
| 9.850227 d | 55.9 | 1.16 | 4.745 | 41 | candidate |
| 73.81888 d | 144.4 | 0.946 | 4.584 | 3 | candidate |
| 67.89395 d | 115.6 | 1.85 | 4.541 | 13 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 2, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

