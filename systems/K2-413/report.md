# K2-413

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 423610130 | 2 | 2 min | 26,351 | 2459448 to 2460828 |
| K2 | ktwo246078343 | 2 | 29 min, 59 s | 18,364 | 2457738 to 2458384 |

## K2-413 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 1.77) | — | — | — | — | — | — | — | not run |
| K2 | 100 | not recovered (fold SNR 6.38) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.77; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.38; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-413 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| K2 | 16 | folded (SNR 7.1) | — | 0.03653 +0.00892 −0.00910 | 87.11 +0.76 −1.12 | 0.882 +0.099 −0.159 | 17.46 +2.42 −2.46 | 1.294 +0.377 −0.316 | 1335 +731 −582 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 20 transits folded at one period: T0 2458059.00592 ± 0.00542, P 5.3312023 ± 0.000155 d, 589 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-413 c folded, K2](figures/K2-413_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-413 b, K2-413 c subtracted; 26,223 points over 1380.31 d, white noise 11700 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.704326 d | 12450 | 0.415 | 6.845 | 5 | candidate |
| 9.153662 d | 9870 | 0.713 | 6.37 | 4 | candidate (single event: one transit carries 65% of the SNR²) |
| 7.544241 d | 7736 | 0.727 | 5.981 | 6 | alias (single event: one transit carries 57% of the SNR²) |
| 9.724421 d | 8316 | 0.859 | 5.851 | 4 | candidate (single event: one transit carries 67% of the SNR²) |
| 0.5860303 d | 1634 | 1.25 | 5.493 | 63 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-413 b, K2-413 c subtracted; 18,086 points over 645.876 d, white noise 2034 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 15.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.17678 d | 13900 | 3.2 | 63.51 | 3 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 255.8; odd/even transits offset by -22.5 min (14.7σ): an eccentric eclipsing binary at 58.3536 d?) |
| 50.9693 d | 17620 | 3.48 | 58.47 | 2 | residue (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, -8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.6σ; odd/even depths differ by 13.5σ (21622 and 13453 ppm): an eclipsing binary at 101.9386 d?; odd/even transits offset by -4.8 min (4.2σ): an eccentric eclipsing binary at 101.9386 d?) |
| 9.725254 d | 4828 | 3.88 | 45.37 | 9 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 422.1; odd/even depths differ by 7.1σ; odd/even depths differ by 6.0σ (5688 and 4376 ppm): an eclipsing binary at 19.4505 d?; odd/even transits offset by 41.0 min (19.0σ): an eccentric eclipsing binary at 19.4505 d?) |
| 36.96689 d | 23170 | 2.63 | 45.33 | 1 | residue (1 transit with data) |
| 48.62639 d | 7824 | 4.46 | 45.07 | 3 | residue (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 734.0; odd/even depths differ by 28.7σ; odd/even depths differ by 25.5σ (11504 and 2615 ppm): an eclipsing binary at 97.2528 d?; odd/even transits offset by -125.9 min (9.8σ): an eccentric eclipsing binary at 97.2528 d?) |

![Periodogram, K2](figures/residual_k2.svg)

