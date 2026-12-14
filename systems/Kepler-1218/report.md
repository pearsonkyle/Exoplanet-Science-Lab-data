# Kepler-1218

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159763595 | 8 | 30 min, 10 min, 2 min | 84,104 | 2458711 to 2460559 |
| Kepler | kplr008494617 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1218 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | folded (SNR 14.4) | — | 0.00938 +0.00030 −0.00032 | 89.74 +0.18 −0.26 | 0.118 +0.116 −0.083 | 25.55 +0.91 −0.90 | 6.837 +0.202 −0.238 | 88 +6 −6 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455700.17751 ± 0.00631, P 22.9225588 ± 0.000343 d, 84.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1218 b folded, Kepler](figures/Kepler-1218_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1218 b subtracted; 83,692 points over 1847.82 d, white noise 12370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.64724 d | 35630 | 3.17 | 11.43 | 2 | candidate (single event: one transit carries 91% of the SNR²) |
| 97.55737 d | 25500 | 2.91 | 10.27 | 3 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 11, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (23127 and 59406 ppm): an eclipsing binary at 195.1147 d?) |
| 68.85059 d | 21370 | 1.37 | 10.26 | 2 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 9, 5.5σ; another planet's transit or a gap's edge?)) |
| 74.71392 d | 22150 | 2.46 | 9.209 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 14, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.3σ (39952 and 9425 ppm): an eclipsing binary at 149.4278 d?) |
| 56.43646 d | 23300 | 2.69 | 9.094 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 19, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (4721 and 35892 ppm): an eclipsing binary at 112.8729 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1218 b subtracted; 64,552 points over 1459.45 d, white noise 152.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.84866 d | 50.65 | 1.28 | 5.207 | 69 | candidate |
| 5.781606 d | 38.02 | 1.17 | 5.173 | 85 | alias |
| 12.30272 d | 32.88 | 3.3 | 5.136 | 110 | candidate |
| 6.711375 d | 32.49 | 1.72 | 4.986 | 197 | candidate |
| 2.158792 d | 27.05 | 0.819 | 4.974 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

