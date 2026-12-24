# Kepler-1393

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120255638 | 9 | 30 min, 2 min | 126,303 | 2458683 to 2460533 |
| Kepler | kplr004991208 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1393 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 432 | folded (SNR 10.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 465 transits folded at one period: T0 2455671.99681 ± 0.00188, P 2.4435821 ± 0.0000111 d, 50.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1393 b subtracted; 125,787 points over 1849.77 d, white noise 5623 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.83. Listed: 70.4194 d (13040 ppm, SNR 17.16, 2 transits); 90.03274 d (12370 ppm, SNR 16.44, 2 transits); 98.72742 d (12020 ppm, SNR 16.34, 2 transits); 88.64487 d (11110 ppm, SNR 16.24, 2 transits); 96.85145 d (10110 ppm, SNR 15.46, 2 transits); 85.25172 d (10370 ppm, SNR 15.23, 2 transits); 57.27672 d (10440 ppm, SNR 14.43, 4 transits); 86.26981 d (10540 ppm, SNR 14.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.4194 d | 13040 | 1.81 | 17.16 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 4, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.7σ; odd/even depths differ by 18.6σ (3680 and 34276 ppm): an eclipsing binary at 140.8388 d?) |
| 90.03274 d | 12370 | 1.81 | 16.44 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, 16.0σ; another planet's transit or a gap's edge?)) |
| 98.72742 d | 12020 | 1.96 | 16.34 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.2σ; odd/even depths differ by 19.2σ (33518 and 2749 ppm): an eclipsing binary at 197.4548 d?) |
| 88.64487 d | 11110 | 2.13 | 16.24 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.5σ; odd/even depths differ by 19.5σ (32962 and 2978 ppm): an eclipsing binary at 177.2897 d?) |
| 96.85145 d | 10110 | 2.48 | 15.46 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 3, 17.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1393 b subtracted; 50,464 points over 1437.38 d, white noise 142.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.97063 d | 194.7 | 3.03 | 6.686 | 7 | candidate (one transit deviates (epoch 14, 2.9σ; another planet's transit or a gap's edge?)) |
| 8.802906 d | 53.78 | 2.34 | 6.452 | 118 | candidate |
| 4.80142 d | 31.35 | 2.87 | 5.717 | 219 | candidate |
| 18.20759 d | 61.34 | 2.53 | 5.486 | 60 | candidate (one transit deviates (epoch 73, 4.9σ; another planet's transit or a gap's edge?)) |
| 67.71177 d | 124.7 | 2.34 | 5.378 | 15 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
