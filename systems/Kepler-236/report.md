# Kepler-236

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120044687 | 7 | 2 min | 123,882 | 2459391 to 2460533 |
| Kepler | kplr004725681 | 22 | 29 min, 59 s | 634,899 | 2454965 to 2456391 |

## Kepler-236 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 17.4) | — | 0.02987 +0.00176 −0.00165 | 87.79 +0.10 −0.11 | 0.908 +0.012 −0.015 | 23.53 +0.90 −0.90 | 1.313 +0.060 −0.054 | 892 +108 −96 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455673.92040 ± 0.000988, P 8.2956195 ± 0.0000199 d, 697 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-236 b folded, Kepler](figures/Kepler-236_b_kepler_fold.svg)

## Kepler-236 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 22.1) | — | 0.02866 +0.00078 −0.00085 | 89.53 +0.20 −0.13 | 0.394 +0.094 −0.162 | 47.98 +1.97 −1.92 | 3.625 +0.107 −0.093 | 822 +46 −48 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455666.35511 ± 0.0031, P 23.9679115 ± 0.000181 d, 796 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-236 c folded, Kepler](figures/Kepler-236_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-236 b, Kepler-236 c subtracted; 123,366 points over 1142.48 d, white noise 18530 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.67224 d | 8788 | 2.29 | 6.098 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 12.96522 d | 5498 | 1.01 | 5.091 | 13 | candidate |
| 25.89039 d | 5804 | 1.93 | 5.044 | 6 | unstable |
| 1.346983 d | 2505 | 0.479 | 4.94 | 126 | candidate |
| 17.83427 d | 4726 | 1.46 | 4.822 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-236 b, Kepler-236 c subtracted; 633,345 points over 1426.42 d, white noise 1592 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20639 d | 813.1 | 2.06 | 9.401 | 13 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 15.1) |
| 86.65353 d | 903.5 | 1.5 | 8.09 | 11 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 11, 8.2σ; another planet's transit or a gap's edge?)) |
| 98.47034 d | 833 | 2.02 | 7.557 | 8 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (1303 and 512 ppm): an eclipsing binary at 196.9407 d?) |
| 63.90843 d | 936.2 | 0.641 | 6.6 | 7 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 13, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.7σ (1485 and 448 ppm): an eclipsing binary at 127.8169 d?) |
| 88.53992 d | 685.5 | 1.57 | 6.47 | 11 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

