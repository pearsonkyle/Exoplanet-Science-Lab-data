# Kepler-1853

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164784178 | 3 | 2 min | 46,242 | 2460480 to 2460559 |
| Kepler | kplr009635606 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1853 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.22) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 12) | — | 0.02502 +0.00063 −0.00024 | 89.16 +0.04 −0.04 | 0.911 +0.022 −0.029 | 61.79 +3.47 −2.91 | 2.805 +0.435 −0.316 | 626 +32 −12 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455671.26504 ± 0.00377, P 48.8874928 ± 0.000438 d, 267 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1853 b folded, Kepler](figures/Kepler-1853_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1853 b subtracted; 45,985 points over 79.3177 d, white noise 29350 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.49. Listed: 25.89 d (112400 ppm, SNR 13.9, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.4325 d | 145800 | 0.503 | 14.6 | 1 |  (1 transit with data; odd/even depths differ by 6.8σ (147010 and 39050 ppm): an eclipsing binary at 74.8650 d?) |
| 25.89 d | 112400 | 0.482 | 13.9 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 19.26175 d | 69640 | 0.514 | 11.95 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.1σ (144971 and 32491 ppm): an eclipsing binary at 38.5235 d?) |
| 28.93907 d | 69940 | 0.543 | 11.89 | 3 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 49.3; odd/even depths differ by 8.9σ; odd/even depths differ by 8.8σ (3675 and 110710 ppm): an eclipsing binary at 57.8781 d?) |
| 17.54847 d | 80430 | 0.501 | 11.23 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 3, 6.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1853 b subtracted; 64,562 points over 1459.45 d, white noise 313 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.05989 d | 306.3 | 3.86 | 7.838 | 10 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 10, 10.3σ; another planet's transit or a gap's edge?)) |
| 89.08225 d | 197.7 | 6.01 | 7.772 | 16 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 14.5) |
| 98.06792 d | 291 | 3.34 | 7.586 | 12 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 9, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (433 and 197 ppm): an eclipsing binary at 196.1358 d?) |
| 64.10082 d | 185.2 | 4.17 | 7.275 | 21 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 11.4σ; another planet's transit or a gap's edge?)) |
| 68.98216 d | 185.2 | 5.05 | 7.243 | 19 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 10.9; odd/even depths differ by 3.3σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

