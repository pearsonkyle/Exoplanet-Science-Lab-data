# TIC 32032563

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 32032563 | 32 | 30 min, 10 min, 3 min | 213,753 | 2458325 to 2460988 |

## TIC 32032563 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | folded (SNR 9.52) | — | 0.02828 +0.00162 −0.00169 | 88.79 +0.42 −0.31 | 0.517 +0.106 −0.160 | 24.34 +1.36 −1.29 | 3.873 +0.221 −0.235 | 800 +94 −93 | ok, 55 windows |

TESS: too shallow to time transit by transit; all 77 transits folded at one period: T0 2459656.77943 ± 0.00404, P 13.8345799 ± 0.0000726 d, 743 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 3903 m/s, mass < 51.02 M Jup (95%), e held.

![TIC 32032563 b folded, TESS](figures/TIC_32032563_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 32032563 b subtracted; 212,400 points over 2662.9 d, white noise 2155 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1030000000000. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7444308 d | 1109 | 2.37 | 50.07 | 1059 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 1496.8; odd/even depths differ by 11.8σ; odd/even depths differ by 6.4σ (1386 and 1103 ppm): an eclipsing binary at 1.4889 d?; odd/even transits offset by 46.3 min (72.7σ): an eccentric eclipsing binary at 1.4889 d?) |
| 0.9611341 d | 1184 | 1.7 | 39.92 | 813 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 712.0; odd/even depths differ by 18.6σ; odd/even depths differ by 20.0σ (1856 and 669 ppm): an eclipsing binary at 1.9223 d?; odd/even transits offset by 41.7 min (130.2σ): an eccentric eclipsing binary at 1.9223 d?) |
| 0.5305663 d | 1011 | 0.989 | 34.98 | 1153 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 836.8; odd/even depths differ by 15.5σ; odd/even depths differ by 13.5σ (1440 and 658 ppm): an eclipsing binary at 1.0611 d?; odd/even transits offset by -9.4 min (37.9σ): an eccentric eclipsing binary at 1.0611 d?) |
| 0.7111478 d | 467.9 | 4.66 | 30.41 | 1130 | threshold (inconsistent depths: χ²/dof 864.5; odd/even transits offset by 11.5 min (5.2σ): an eccentric eclipsing binary at 1.4223 d?) |
| 0.5112007 d | 589.1 | 2.11 | 30.28 | 1534 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 930.8) |

![Periodogram, TESS](figures/residual_tess.svg)

