# Kepler-1639

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48217852 | 9 | 2 min | 149,984 | 2459391 to 2460559 |
| Kepler | kplr011176166 | 2 | 29 min | 7,991 | 2455740 to 2456015 |

## Kepler-1639 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.34) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 12.1) | — | 0.02119 +0.00131 −0.00120 | 87.61 +0.25 −0.26 | 0.752 +0.053 −0.059 | 17.97 +0.93 −0.87 | 2.921 +0.179 −0.241 | 449 +57 −49 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455876.23714 ± 0.00254, P 9.8787808 ± 0.000316 d, 401 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1639 b folded, Kepler](figures/Kepler-1639_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1639 b subtracted; 149,323 points over 1168.55 d, white noise 15830 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.33. Listed: 58.47645 d (25310 ppm, SNR 13.48, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.47645 d | 25310 | 1.02 | 13.48 | 3 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 18, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (38001 and 18236 ppm): an eclipsing binary at 116.9529 d?) |
| 95.02308 d | 24060 | 0.87 | 12.21 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?)) |
| 76.01859 d | 23740 | 0.884 | 12.14 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.4σ (36422 and 2522 ppm): an eclipsing binary at 152.0372 d?) |
| 54.29942 d | 21840 | 1.05 | 12.14 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, -6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.6σ (33866 and 1915 ppm): an eclipsing binary at 108.5988 d?) |
| 44.71758 d | 16230 | 1.05 | 11.43 | 5 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 19.0) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1639 b subtracted; 7,959 points over 275.115 d, white noise 288.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.274436 d | 224 | 2.64 | 9.917 | 38 | threshold |
| 2.137204 d | 117 | 2.89 | 7.724 | 77 | alias (one transit deviates (epoch 121, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (214 and 34 ppm): an eclipsing binary at 4.2744 d?) |
| 21.37201 d | 374.5 | 2.25 | 7.346 | 9 | alias (single event: one transit carries 52% of the SNR²) |
| 8.548811 d | 221.4 | 2.81 | 7.025 | 18 | alias |
| 64.10856 d | 515.4 | 2.25 | 6.875 | 4 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)
