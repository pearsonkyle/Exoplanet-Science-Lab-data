# Kepler-1337

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158324326 | 2 | 2 min | 29,743 | 2460480 to 2460559 |
| Kepler | kplr009881077 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1337 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 19.1) | — | 0.02916 +0.00107 −0.00114 | 89.02 +0.08 −0.07 | 0.788 +0.031 −0.036 | 45.84 +2.05 −1.83 | 2.688 +0.133 −0.112 | 850 +64 −65 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455700.63646 ± 0.00209, P 24.4003305 ± 0.000121 d, 704 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1337 b folded, Kepler](figures/Kepler-1337_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1337 b subtracted; 29,578 points over 79.3179 d, white noise 39780 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.63924 d | 35310 | 6.1 | 9.686 | 2 | unstable (single event: one transit carries 97% of the SNR²) |
| 27.98925 d | 35920 | 5.33 | 9.575 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 25.98377 d | 35210 | 5.41 | 9.499 | 1 |  (1 transit with data) |
| 12.99837 d | 29250 | 4.67 | 8.445 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 4, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 22.27529 d | 20900 | 5.14 | 8.396 | 2 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1337 b subtracted; 64,578 points over 1459.45 d, white noise 540.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.05026 d | 651.8 | 2 | 8.146 | 14 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 14, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.6σ (283 and 1012 ppm): an eclipsing binary at 190.1005 d?) |
| 72.37656 d | 780.8 | 1.11 | 8.112 | 6 | threshold (odd/even depths differ by 4.4σ (1202 and 358 ppm): an eclipsing binary at 144.7531 d?) |
| 34.01974 d | 498.9 | 1.21 | 7.807 | 17 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 13.7; odd/even depths differ by 4.7σ) |
| 31.45175 d | 403.4 | 1.28 | 7.204 | 27 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 44, 15.4σ; another planet's transit or a gap's edge?)) |
| 37.87379 d | 353.3 | 2.15 | 7.196 | 35 | threshold (inconsistent depths: χ²/dof 2.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

