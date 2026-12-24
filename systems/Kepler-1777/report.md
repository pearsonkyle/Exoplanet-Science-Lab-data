# Kepler-1777

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122374509 | 7 | 30 min, 2 min, 10 min | 80,647 | 2458683 to 2460533 |
| Kepler | kplr002438513 | 25 | 29 min, 59 s | 641,613 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 14.91 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 2.783 mmag (an upper bound).

## Kepler-1777 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 25.2) | — | 0.02150 +0.00058 −0.00052 | 88.32 +0.12 −0.15 | 0.751 +0.030 −0.029 | 25.57 +1.04 −1.13 | 2.524 +0.062 −0.064 | 462 +25 −22 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455678.74206 ± 0.00202, P 12.1841642 ± 0.0000597 d, 399 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 6472 m/s, mass < 76.16 M Jup (95%), e held.

![Kepler-1777 b folded, Kepler](figures/Kepler-1777_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1777 b subtracted; 80,307 points over 1849.77 d, white noise 12660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 46.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.45469 d | 511900 | 3.16 | 130.8 | 1 | alias (1 transit with data) |
| 95.31211 d | 511000 | 3.18 | 130.8 | 1 | threshold (1 transit with data; odd/even depths differ by 73.1σ (28706 and 518001 ppm): an eclipsing binary at 190.6242 d?; odd/even transits offset by 79.1 min (6.0σ): an eccentric eclipsing binary at 190.6242 d?) |
| 83.21698 d | 197400 | 2.9 | 82.12 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 80.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 101.4σ; odd/even depths differ by 102.5σ (12753 and 529703 ppm): an eclipsing binary at 166.4340 d?) |
| 56.81805 d | 182300 | 2.9 | 78.61 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 84.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 104.1σ; odd/even depths differ by 104.6σ (9502 and 529184 ppm): an eclipsing binary at 113.6361 d?) |
| 82.31352 d | 186000 | 2.91 | 78.2 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 83.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 104.5σ; odd/even depths differ by 105.0σ (1977 and 528728 ppm): an eclipsing binary at 164.6270 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1777 b subtracted; 639,898 points over 1426.42 d, white noise 245.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 8.360646 d (115.6 ppm, SNR 13.54, 144 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.360646 d | 115.6 | 6.23 | 13.54 | 144 | threshold (inconsistent depths: χ²/dof 3.3) |
| 16.72137 d | 126.1 | 6.39 | 10.57 | 72 | alias (inconsistent depths: χ²/dof 3.6; secondary eclipse at phase 0.502, 69% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 25.08207 d | 148.1 | 6.21 | 10.12 | 49 | alias (inconsistent depths: χ²/dof 4.1) |
| 4.180393 d | 62.63 | 5.35 | 9.632 | 287 | alias (inconsistent depths: χ²/dof 2.6; odd/even depths differ by 9.1σ; odd/even depths differ by 8.6σ (121 and 10 ppm): an eclipsing binary at 8.3608 d?) |
| 77.74789 d | 296.1 | 3.76 | 9.363 | 17 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 24.1; odd/even depths differ by 7.4σ; odd/even depths differ by 6.8σ (110 and 538 ppm): an eclipsing binary at 155.4958 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1777 b subtracted; 720,220 points over 5568.63 d, white noise 1051 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 43.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.45384 d | 261.2 | 6.37 | 10.44 | 18 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 17.0; odd/even depths differ by 6.3σ; odd/even depths differ by 5.8σ (110 and 403 ppm): an eclipsing binary at 182.9077 d?) |
| 77.74618 d | 307.3 | 3.47 | 9.695 | 18 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 26.4; odd/even depths differ by 7.7σ; odd/even depths differ by 7.4σ (108 and 575 ppm): an eclipsing binary at 155.4924 d?) |
| 81.45313 d | 342.8 | 3.33 | 9.417 | 16 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 17.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.8σ (186 and 540 ppm): an eclipsing binary at 162.9063 d?) |
| 79.93423 d | 308.3 | 4.47 | 9.003 | 14 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 34.4; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (176 and 426 ppm): an eclipsing binary at 159.8685 d?) |
| 75.95581 d | 290.2 | 3.25 | 8.836 | 18 | candidate (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 25.5) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
