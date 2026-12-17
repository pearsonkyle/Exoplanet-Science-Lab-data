# Kepler-852

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28089606 | 11 | 30 min, 10 min, 3 min, 2 min | 108,219 | 2458683 to 2460584 |
| Kepler | kplr011043167 | 13 | 29 min, 59 s | 90,337 | 2454965 to 2456424 |

## Kepler-852 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.86) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 24.4) | — | 0.02103 +0.00071 −0.00065 | 88.10 +0.12 −0.12 | 0.877 +0.014 −0.015 | 26.46 +1.34 −1.17 | 6.775 +0.138 −0.133 | 442 +30 −27 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455692.09892 ± 0.00564, P 44.9308400 ± 0.000602 d, 299 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-852 b folded, Kepler](figures/Kepler-852_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-852 b subtracted; 107,627 points over 1900.97 d, white noise 9448 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.51423 d | 9948 | 2.21 | 6.927 | 4 | unstable (single event: one transit carries 65% of the SNR²) |
| 97.02656 d | 12060 | 2.03 | 6.569 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 90.96256 d | 5250 | 4.73 | 6.546 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 60.64171 d | 5250 | 4.73 | 6.546 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 80.60808 d | 6487 | 4.25 | 6.484 | 2 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-852 b subtracted; 90,090 points over 1459.45 d, white noise 192.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.58944 d | 191.4 | 2.01 | 5.894 | 10 | candidate (odd/even transits offset by 53.6 min (3.8σ): an eccentric eclipsing binary at 169.1789 d?) |
| 17.37073 d | 78.9 | 2.03 | 5.521 | 57 | alias |
| 10.85571 d | 86.34 | 0.921 | 5.29 | 3 | alias |
| 13.64603 d | 79.26 | 1.29 | 4.995 | 47 | alias |
| 18.29499 d | 66.5 | 2.41 | 4.981 | 57 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

