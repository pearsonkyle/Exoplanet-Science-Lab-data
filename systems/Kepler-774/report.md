# Kepler-774

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122780849 | 7 | 30 min, 10 min, 2 min, 3 min | 43,247 | 2458683 to 2460367 |
| Kepler | kplr003114811 | 17 | 29 min, 59 s | 137,798 | 2454954 to 2456424 |

## Kepler-774 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 22.6) | — | 0.01156 +0.00033 −0.00037 | 87.36 +0.56 −0.46 | 0.529 +0.069 −0.093 | 11.53 +0.59 −0.54 | 6.329 +0.210 −0.130 | 134 +8 −8 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455684.49241 ± 0.00536, P 11.0895328 ± 0.00014 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-774 b folded, Kepler](figures/Kepler-774_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-774 b subtracted; 42,918 points over 1684.07 d, white noise 2793 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 60.1. Listed: 97.74266 d (419700 ppm, SNR 327.9, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.74266 d | 419700 | 2.01 | 327.9 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -157.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 198.8σ; odd/even depths differ by 226.5σ (680314 and 90466 ppm): an eclipsing binary at 195.4853 d?) |
| 75.52842 d | 416700 | 2.01 | 327.4 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -156.0σ; another planet's transit or a gap's edge?)) |
| 51.99395 d | 474500 | 1.53 | 321 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -167.4σ; another planet's transit or a gap's edge?)) |
| 86.71 d | 172400 | 1.68 | 211.9 | 3 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 51464.0; odd/even depths differ by 317.1σ; odd/even depths differ by 326.7σ (703790 and 35062 ppm): an eclipsing binary at 173.4200 d?) |
| 63.36503 d | 183000 | 1.55 | 210.6 | 3 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 49638.9; odd/even depths differ by 216.6σ; odd/even depths differ by 221.6σ (831 and 388019 ppm): an eclipsing binary at 126.7301 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-774 b subtracted; 137,230 points over 1470.43 d, white noise 114.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.27324 d | 126.9 | 1.68 | 7.591 | 29 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 39, 20.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (184 and 82 ppm): an eclipsing binary at 74.5465 d?) |
| 71.8467 d | 103.2 | 4.64 | 6.781 | 18 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 20, 11.1σ; another planet's transit or a gap's edge?)) |
| 8.760121 d | 55.06 | 1.39 | 6.623 | 114 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 167, 22.0σ; another planet's transit or a gap's edge?)) |
| 9.556503 d | 47.5 | 1.86 | 6.151 | 127 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 153, 24.5σ; another planet's transit or a gap's edge?)) |
| 7.206355 d | 48.69 | 1.16 | 6.108 | 64 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 204, 25.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

